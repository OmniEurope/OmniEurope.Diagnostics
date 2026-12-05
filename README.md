<!-- SPDX-License-Identifier: EUPL-1.2 -->
# OmniEurope.Diagnostics

A Razor class library that adds **a request performance page** and **an application logs page** to an ASP.NET Core
application, kept to the bare minimum: **no theme, no styling, no third-party dependency**, with a collector memory
budget of 2 MiB by default.
Licensed under EUPL-1.2, in three NuGet packages:

| Package | For | Holds |
|---|---|---|
| `OmniEurope.Diagnostics` | an ASP.NET Core host | the pages and their endpoints (`MapOmniPerformance`, `MapOmniLogs`), antiforgery, `AddOmniPerformance`, `AddOmniLogs`; depends on Core |
| `OmniEurope.Diagnostics.Core` | any host, a Blazor Hybrid application included | the recorder, the operations API, the `OmniPerformanceView` component, the file logger and the log reading services; no ASP.NET Core shared framework |
| `OmniEurope.Diagnostics.Maui` | a .NET MAUI Blazor Hybrid application on Windows | one registration call (`UseOmniDiagnostics`): file logs in the application data folder, the log reading services, the recorder started at application start, the save dialog export; depends on Core |

The namespaces are the same in Core and the ASP.NET Core package: moving a type between them only needs a recompile.

## Usage

```powershell
dotnet add package OmniEurope.Diagnostics
```

```csharp
builder.Services.AddOmniPerformance();                      // collector + what the page needs
app.MapOmniPerformance().RequireAuthorization("Admin");     // the page, on /performance
```

`MapOmniPerformance("/admin/performance")` changes the address. The figures describe the site: protect the page with
the application's authorization policy.

A host that shows the figures itself (an API serving `RequestPerformanceRecorder.Summarize()`, a page in its own
look) registers the collector alone with `AddOmniPerformanceCollector()`, same settings: it gets neither the Razor
component services nor localization. `MapOmniPerformance` then refuses to start, since the page requires
`AddOmniPerformance()`.

## Settings

The `OmniPerformance` section of the host configuration (appsettings, `OmniPerformance__Window` environment
variables...), then `AddOmniPerformance(o => ...)`, which has the last word:

| Setting | Default | Purpose |
|---|---|---|
| `Window` | `7.00:00:00` (7 days) | How far back the figures go, in memory, reset on restart. |
| `SlowestCount` | `20` | How many of the slowest requests of the whole window are listed. |
| `MemoryLimitBytes` | `2097152` (2 MiB) | Memory held by the collector, allocated once at startup. |
| `RouteFilter` | probes, framework and static files left out | Routes measured (code only); never applies to operations. |
| `Instruments` | none | The host's own histograms recorded as operations (see below). |

A setting that leaves nothing to measure (a zero window or count, a window reaching back before the first calendar
date, a limit too low for the chosen window) is refused when the application starts.

## What the package does

- **Server-side collector, no middleware**: `RequestPerformanceRecorder` listens to the duration measurement
  ASP.NET Core already publishes for every request (`http.server.request.duration`), grouped by route template
  (`/orders/{id}`, never the concrete address). Two hosts in one process never mix their figures.
- **Bounded memory**: the limit is shared between the list of the slowest requests (served first) and a ring of
  requests for the percentiles, allocated once: when it is full, the newest request takes the oldest one's place.
  Nothing grows with traffic; a test measures the bytes allocated by a full week and checks they stay under the
  limit. Outside that limit: the route template cache (one entry per application route) and, while the page renders,
  a single copy of the ring for the percentiles, also measured under the limit by a test.
- **Slowest requests first**: the `SlowestCount` slowest requests of the whole window are kept apart from the ring
  (the `SlowestCount` worst of each hour), so a busy site never loses them. One limit: on the oldest hour, partly out
  of the window, a request that was not in its hour's ranking cannot replace an expired one.
- **Per-route percentiles**: call count, median, 95th and 99th percentiles, maximum, computed on the requests in the
  ring; the page states since when they count and when the ring dropped some. Nearest rank, no interpolation: every
  figure is a real request.
- **Page**: a complete HTML document, served by an ordinary endpoint (independent of the application's Blazor
  router) and left out of the measurements, so it never ranks among the slow calls. Texts in French, English served
  according to the request culture (`UseRequestLocalization`).
- **For a live page**: `RequestPerformanceRecorder.WaitForChangeAsync(ct)` completes as soon as a measured request
  has been recorded since the previous wait; the requests arriving between two waits give a single signal, a route
  the filter leaves out gives none. It is meant for one consumer (a background service that tells the open pages and
  spaces its announcements itself): two simultaneous waits share the signals, each one waking a single wait. If the
  pages read the figures through an application endpoint, leave it out of the measurements (`.DisableHttpMetrics()`),
  otherwise every read raises the signal again.

## Operations timed by the host

Besides the requests, the recorder keeps the operations the application times itself (reading a file, loading a
screen). They share the window, the slowest list, the memory limit and the change signal with the requests, are
grouped by name like routes, and are never filtered by `RouteFilter`:

```csharp
var recorder = services.GetRequiredService<RequestPerformanceRecorder>();
recorder.RecordOperation("Import file", elapsed, succeeded: true);

using (var timing = recorder.StartOperation("Load screen"))   // timed on the recorder's TimeProvider
{
    try { await LoadAsync(); }
    catch { timing.Fail(); throw; }
}
```

The name is kept as given, trimmed, case included; like a route template it names a family, never an identifier
(each distinct name stays in memory for the life of the process). On a `RequestTimingSample` an operation has an empty
`Method` and a `StatusCode` of 0 (succeeded) or 1 (failed); `IsOperation` and `Succeeded` read that convention.

An application that already publishes its own histograms names them in `Instruments`:

```csharp
builder.Services.AddOmniPerformanceCollector(o => o.Instruments.Add(new PerformanceInstrument
{
    MeterName = "MyApp.Import", InstrumentName = "myapp.import.duration", NameTag = "operation", // the default tag
}));
```

Such a histogram is heard whatever its meter's scope (a `new Meter(...)` has none), with `double` or `long`
measurements, and only when its unit is `s` (seconds) or `ms` (milliseconds): any other unit, or none, is not heard,
since its scale would be a guess. The operation is named by the tag's value (a measurement without it is ignored)
and failed when the measurement carries an `error.type` tag or an `outcome` tag equal to `failure` or `error`.

## Without ASP.NET Core: the Core package

`OmniEurope.Diagnostics.Core` references only packages (`Microsoft.AspNetCore.Components.Web` and
`Microsoft.Extensions.*`), never the `Microsoft.AspNetCore.App` shared framework, so a .NET MAUI Blazor Hybrid or other
desktop application can use it:

```csharp
builder.Services.AddLocalization();
builder.Services.AddOmniPerformanceCollector();             // the recorder, without any page
builder.Services.AddOmniLogJournal(o => o.Directory = logFolder); // an absolute folder; ILogJournal, ILogRuleStore, ILogChanges
var app = builder.Build();
app.Services.GetRequiredService<RequestPerformanceRecorder>().Start(); // no hosted service runs in such a host
```

`Start()` is idempotent and is what the host's `StartAsync` calls; `RecordOperation` and `StartOperation` work even
when it is never called. Without a usable `IHostEnvironment` (none registered, or the one a .NET MAUI application
registers, whose content root is not implemented), a relative log folder is relative to
`AppContext.BaseDirectory`.

The figures are shown in any Blazor page of the host by the embeddable `OmniPerformanceView` component, a fragment
(no `<html>`, no class, no style, no script) placed under the host's own heading, layout and authorization; its
section headings are `h2`, an operation shows its outcome instead of a method and a status, and a refresh button
reads the figures again in an interactive render mode or a Blazor Hybrid web view (static rendering shows none):

```razor
@page "/diagnostics/performance"
@using OmniEurope.Diagnostics.Components

<h1>Performance</h1>
<OmniPerformanceView />
```

The logs are read in the same way by the embeddable `OmniLogsView`, an interactive, unstyled component for a Blazor
Hybrid web view or any interactive render mode (it talks to the services directly: no HTTP, no query string, no
script). It lists the journal and excluded tabs with their counts, the filters (file, minimum level, from and to read
as UTC, text) with a button to apply them and one to clear them, one page of entries newest first (`LogsOptions.PageSize`),
each entry's details (message, exception, properties) and a button to filter on its correlation id, the exclusion rules
(add, enable, disable, delete) and the purge of old files, which first shows how many files it would delete and asks
for a confirmation. A follow mode reads again whenever `ILogChanges` reports a change, and stops with the component.
A failing service is shown as text, never thrown out of the component; static rendering draws the first page of the
journal without any control.

```csharp
builder.Logging.AddOmniFileLogging(logFolder);                    // the files the view reads
builder.Services.AddLocalization();
builder.Services.AddOmniLogJournal(o => o.Directory = logFolder); // ILogJournal, ILogRuleStore, ILogChanges
builder.Services.AddSingleton<ILogFileExport, MyLogFileExport>(); // optional: export and download
```

```razor
@using OmniEurope.Diagnostics.Components

<h1>Logs</h1>
<OmniLogsView />
```

Exporting the selection (CSV, cells that a spreadsheet could run as a formula neutralised) and downloading the
selected file go through the `ILogFileExport` the host registers (a save dialog on the desktop, say): the package
registers none, and without one those two buttons are not drawn.

## .NET MAUI Blazor Hybrid (Windows): the MAUI package

`OmniEurope.Diagnostics.Maui` (Windows only for now: it targets `net11.0-windows10.0.19041.0`, the platform it is
built and proved on) depends on Core and `Microsoft.Maui.Controls`. One call in `MauiProgram.CreateMauiApp`
registers everything a Blazor Hybrid application needs:

```csharp
var builder = MauiApp.CreateBuilder();
builder.UseMauiApp<App>();
builder.Services.AddMauiBlazorWebView();
builder.UseOmniDiagnostics();            // optionally: builder.UseOmniDiagnostics(o => o.LogDirectory = "...")
return builder.Build();
```

- **File logs**: the file logger writes into the `logs` folder of `FileSystem.AppDataDirectory`
  (`OmniMauiDiagnosticsOptions.LogDirectory`, or `OmniLogs:File:Directory` in the configuration, overrides it).
- **Log reading**: `ILogJournal`, `ILogRuleStore` and `ILogChanges` read the same folder, listing `*.json;*.log` by
  default (`LogFilePattern`, or `OmniLogs:FilePattern`, overrides it), so a plain-text `.log` the application already
  writes, a crash log for instance, stays readable next to the JSON files; `.log` files are read as plain text.
- **Performance**: the recorder is registered and **started at application start** by an `IMauiInitializeService`,
  since a MAUI host runs no hosted service and would otherwise never start it. The initializer first checks the options
  as a server host does when it starts: an invalid option stops the application at launch. The recorder and the file
  logger are disposed with the container.
- **Export**: an `ILogFileExport` offers an exported log file through the Windows save dialog (`FileSavePicker`
  attached to the current window); cancelling the dialog writes nothing. It is registered only when the host has not
  registered its own, so a host can replace it.
- `ConfigureFileLogging`, `ConfigureLogs` and `ConfigurePerformance` on `OmniMauiDiagnosticsOptions` reach the
  options of the underlying services (retention, page size, instruments...).

The pages are the host's own Razor components, as in the previous section (`OmniPerformanceView`, `OmniLogsView`). A runnable
Windows sample, unpackaged, lives in `samples/OmniEurope.Diagnostics.Sample.Maui`; the MAUI projects have their own
solution, `OmniEurope.Diagnostics.Maui.slnx` (workload `maui-windows`), so that `OmniEurope.Diagnostics.slnx` still
builds anywhere.

## What it deliberately does not do

- **No theme or styling**: no CSS, no script, no icons, no layout. The markup is semantic (headings, tables) so it
  stays readable without a stylesheet. Styling belongs to the application or its component library, which depends on
  this package, never the other way round.
- **No standalone Blazor WebAssembly for the pages**: the request collector and the pages of `OmniEurope.Diagnostics`
  live in the server process and require an ASP.NET Core host (Blazor Web App, Blazor Server, API). The Core package
  runs in any .NET process that hosts Blazor components, a Blazor Hybrid application included; it ships no routable
  page.
- Nothing beyond the page: the page provided does not refresh itself (reloading it reads the figures again; the
  signal above serves the application's own pages), no history beyond the window or across a restart, no data sent
  anywhere.

## Logs page

A second page reads the host's JSON log files. The package writes them itself, or the host writes them with
Serilog; the package depends on neither Serilog nor any other logging library.

With the package's own file logger:

```csharp
builder.Logging.AddOmniFileLogging("logs");                 // or the OmniLogs:File section of the configuration
builder.Services.AddOmniLogs();                             // reads the logger's folder when OmniLogs:Directory is empty
app.MapOmniLogs().RequireAuthorization("Admin");            // the pages, under /logs
```

With Serilog, for instance `Serilog.Sinks.File` and `Serilog.Formatting.Compact`:

```csharp
builder.Host.UseSerilog((context, configuration) => configuration
    .ReadFrom.Configuration(context.Configuration)
    .WriteTo.File(new CompactJsonFormatter(), "logs/app-.json", rollingInterval: RollingInterval.Day));

builder.Services.AddOmniLogs(o => o.Directory = "logs");    // or the OmniLogs section of the configuration
app.MapOmniLogs().RequireAuthorization("Admin");            // the pages, under /logs
```

**The pages show the application's logs and delete files: they MUST be protected.** `MapOmniLogs` returns a route
group: one `.RequireAuthorization(...)` covers the journal, the download, the rules and the purge.

- **Journal** (`GET /logs`): entries newest first, one page at a time, with a GET filter form (file, minimum level,
  from and to in UTC, text searched in the message, the category, the exception and the correlation id), a detail
  per entry (message, exception, properties, a link to every entry of the same request), follow mode (`?follow=1`,
  the page reloads itself), the download of the selected file and the CSV export of the whole selection.
- **Exclusion rules** (`/logs/rules`): a rule moves to the "excluded lines" tab the entries whose rendered message
  contains a text (ignoring case) and, optionally, whose category is exactly a given one. A rule only filters the
  view, nothing is deleted. The rules are saved as JSON in the rules file of the folder, written atomically.
- **Purge** (`POST /logs/purge`): deletes the log files older than a number of days, after a confirmation box; it
  only touches the files of the folder matching the pattern, never the rules file.
- **Formats**: Serilog's compact JSON (CLEF: `@t`, `@l`, `@mt`, `@m`, `@x`, `@tr` and the properties), the plain
  `JsonFormatter` (`Timestamp`, `Level`, `MessageTemplate`, `RenderedMessage`, `Exception`, `Properties`) and a flat
  JSON line (`Timestamp`, `Level`, `Message`, `SourceContext`, `Exception`, `CorrelationId` and the other
  properties at the top level). Levels are Serilog's names or Microsoft's (`Trace` reads as Verbose, `Critical` as
  Fatal). The
  message is the rendered one when the file has it, otherwise the template with its properties substituted
  (strings without quotes, `{Name:format}` for numbers and dates, invariant culture). A line that is not such an
  event is skipped and counted on the page; a last line still being written is left for the next read.
- **Safety**: a `file` parameter must be a bare name present in the folder listing (no separator, no `..`, no rooted
  path), otherwise the request is refused; every output is HTML-encoded; the CSV export neutralises cells starting
  with `=`, `+`, `-`, `@`; every form carries an antiforgery token that the posts validate themselves
  (`IAntiforgery.IsRequestValidAsync`), so the host needs no `UseAntiforgery()` for these pages (calling it does no
  harm); files are opened shared for writing and deleting, so the sink keeps writing and rolling.

The `OmniLogs` section of the host configuration, then `AddOmniLogs(o => ...)`, which has the last word:

| Setting | Default | Purpose |
|---|---|---|
| `Directory` | required, or the file logger's | The folder the log files are written to; relative to the content root. Only its own files are read. Left empty with `AddOmniFileLogging()`, it is the logger's folder. |
| `FilePattern` | `*.json` | The log files of the folder (file-name wildcards, no path; several separated by `;`, `*.json;*.log`). With the logger's folder, `{FilePrefix}*.json`. A `.log` file is read as plain text: a line starting with an ISO date, bare or between brackets (`[2026-11-12 11:09:34.613 +01:00]`), opens an entry; a level name after it (`Warning`, `[WRN]`, `Critical`...) sets its level (Information otherwise) and a word ending with a colon right after the level is its category; the lines after it without a date continue its message (a stack trace, a detail line), and lines made only of dashes or equal signs are skipped. A file without dates keeps one entry per line, dated by its last write. |
| `RulesFile` | `omni-log-rules.json` | The rules file, inside the folder; never listed as a log, never purged. |
| `PageSize` | `50` | Entries per page, 1 to 1000. |
| `MaxBytesRead` | `16777216` (16 MiB) | Log text read per request, 4 KiB to 1 GiB: newest files first, a large file from its end; the page says when older entries were left out. |
| `FollowRefreshSeconds` | `5` | Reload period of follow mode, 1 to 3600. |

A missing folder setting or an out-of-range value is refused when the application starts.

### File logger

`builder.Logging.AddOmniFileLogging(...)` adds an `ILoggerProvider` (alias `OmniFile`, so the usual filters apply:
`Logging:OmniFile:LogLevel:Default`) that writes one JSON object per line in the compact Serilog format: `@t`,
`@l`, `@mt`, `@m`, `@x`, `@tr`, `@sp`, the category as `SourceContext`, `EventId`, the entry's properties and its
scopes' properties (ASP.NET Core adds `RequestId`, `RequestPath`...) at the top level. Logging only queues the line:
one background task writes it, so a request never waits for the disk; a full queue or a failed write loses the
entry, counts it and reports the count in one warning line once writing works again. Nothing is ever thrown into
the application. After a failed flush or close the count is an upper bound (the disk may already hold part of
the lines counted), and lines still queued when shutdown stops waiting for the writer (five seconds) are neither
written nor counted.

Files are named `{FilePrefix}[-{Instance}]-yyyyMMdd.json` (UTC day), continued in `.1.json`, `.2.json`... above the
size cap; two processes sharing a folder give themselves different `Instance` values. Retention treats every file
named `{FilePrefix}-...-yyyyMMdd.json` as its own, so prefix `app` also deletes the old files of another
application writing `app-web-...` to the same folder: give each application its own folder, or a prefix that is
not another prefix followed by `-`. The `OmniLogs:File` section,
then `AddOmniFileLogging(o => ...)`, which has the last word:

| Setting | Default | Purpose |
|---|---|---|
| `Directory` | `logs` in Development, else `{CommonApplicationData}/{ApplicationName}/logs` | The folder the files are written to; relative to the content root. The default applies when a host environment is registered with an application name; without one (a MAUI application) the folder is required. The account running the application needs write access to a default under `CommonApplicationData`. |
| `FilePrefix` | `app` | The start of every file name: letters, digits, `-`, `_`, `.`, 64 at most. |
| `Instance` | none | Added to the file name, cleaned to a host-name-like token. |
| `MinLevel` | `Information` | The lowest level written. |
| `RetentionDays` | `30` | Files of this prefix (every instance, and any prefix that continues it after a `-`) older than that are deleted, at most once an hour; `0` never deletes. A file that cannot be deleted (held open, read-only) is kept and reported by a warning line in the current log file. |
| `MaxFileBytes` | `104857600` (100 MiB) | Size above which the day continues in the next numbered file, 4 KiB to 1 GiB. |
| `QueueCapacity` | `8192` | Entries waiting to be written, 16 to 1048576. |
| `Confidential` | `false` | `true` writes the message template but neither the rendered message nor the values of the properties and scopes, and for an exception its type, HResult and throwing method but neither its message nor its stack trace; the log view then shows the template. The template is written as logged: a message interpolated with `$"..."` carries its values in the template, so log with message templates (`{Path}` holes, analyzer CA2254) when this mode matters. |

In code only, `Filter` (a `Func<FileLogCandidate, bool>`: category, level, event id, message, exception) drops the
entries it refuses before they are formatted, without counting them as lost; a filter that throws keeps the entry.

### Reading the logs in your own screens

`AddOmniLogs()` also registers what the pages are built on, for a host that shows the logs in its own UI;
`AddOmniLogJournal()` (Core package) registers them alone, without pages, Razor components or antiforgery:

- **`ILogJournal`** (scoped): `ListFilesAsync`, `SearchAsync(LogSearch)` (file, minimum level, dates, text, journal
  or excluded tab; every matching entry within `MaxBytesRead`, newest first by default, with the tab counts, the
  rules, the truncation flag and the unreadable lines), `OpenFileAsync` (a shared read stream, null when the name is
  not a listed file) and `PurgeAsync`. `LogSearch.SortBy` (`Timestamp`, `Level` or `Category`) and
  `LogSearch.Descending` (true by default: newest, most severe, Z to A) order the whole result before the tab
  split; entries of the same level or category stay newest first. The caller pages the ordered entries
  (`Skip`/`Take`) without re-sorting, so a virtualized grid stays correct across pages. `LogSearch.Exclusions` takes the caller's
  own exclusions (`LogExclusion`: category and/or message, "contains", case ignored): an entry they match is in
  neither tab nor count. The search reads with asynchronous streams and the opened stream is asynchronous; listing
  and deleting files only touch metadata and run within the call.
- **`ILogRuleStore`**: the exclusion rules (load, add, enable or disable, delete). The default keeps them in the
  rules file; a host that registers its own (a database, say), before or after `AddOmniLogs()`, gets it used by the
  pages and by the journal alike.
- **`ILogChanges`**: a `Changed` event raised, at most every two seconds and once more at the end of a busy period,
  when a log file of the folder is created, written, renamed or deleted. The folder is watched only while someone
  listens; a missing folder is looked for again every ten seconds. An exception thrown by a handler does not stop the other handlers; its first failure is logged once as a warning through `ILogger<LogChangeWatcher>`.

## Dependencies

- Runtime, `OmniEurope.Diagnostics`: the `Microsoft.AspNetCore.App` shared framework and `OmniEurope.Diagnostics.Core`.
- Runtime, `OmniEurope.Diagnostics.Core`: Microsoft packages only, all MIT: `Microsoft.AspNetCore.Components.Web`,
  `Microsoft.Extensions.Diagnostics`, `Microsoft.Extensions.Hosting.Abstractions`, `Microsoft.Extensions.Localization`
  and `Microsoft.Extensions.Options.ConfigurationExtensions`, in the version of the target framework (10.0.x for
  `net10.0`, 11.0.x for `net11.0`). No third-party package.
- Runtime, `OmniEurope.Diagnostics.Maui`: `OmniEurope.Diagnostics.Core` and `Microsoft.Maui.Controls` (MIT), 11.0.x.
  Its Windows save dialog uses the Windows App SDK that MAUI brings, nothing more.
- Sample only (`samples/OmniEurope.Diagnostics.Sample.Maui`, not packed): `Microsoft.AspNetCore.Components.WebView.Maui`
  and `Microsoft.Extensions.Logging.Debug` (MIT).
- Tests only: `xunit.v3` (Apache-2.0), `bunit` (MIT), `Microsoft.AspNetCore.TestHost` (MIT), `coverlet.MTP` (MIT),
  `Microsoft.Testing.Extensions.TrxReport` (MIT).
- Development only: `dotnet-reportgenerator-globaltool` (Apache-2.0), a local tool pinned in `.config/dotnet-tools.json`
  that merges the coverage reports for `-c`; restored on demand, no global install needed.

## Development

```powershell
.\ylaunch.ps1 -t     # build and run the tests
.\ylaunch.ps1 -c     # coverage, blocking floors, then the CRAP gate
```

The MAUI package, its tests and the sample build apart, on Windows with the `maui-windows` workload
(`dotnet workload install maui-windows`):

```powershell
dotnet build OmniEurope.Diagnostics.Maui.slnx --configuration Release
dotnet test --project tests/OmniEurope.Diagnostics.Maui.Tests/OmniEurope.Diagnostics.Maui.Tests.csproj --configuration Release
```

`-c` fails under 95 % of lines or 85 % of branches covered (`scripts/coverage-gate.ps1`), then if a method scores
above 30 on CRAP (`scripts/crap-gate.ps1`, justified exceptions in `.config/crap-exceptions.json`, none so far).
Continuous integration applies the same checks.

Before building, the launcher reports, without blocking, a .NET SDK newer than the one in use and outdated NuGet
packages: the repository opens no automatic update request.

Git flow: `main` for released versions, `develop` for integration. Contributors branch `feature/*` from `develop` and
open a pull request to `develop`; the maintainer commits to `develop` directly. A published GitHub release
(tag `1.0.0` or `v1.0.0`, equal to the version of the three packages, on a commit of `main`) triggers the NuGet
publication of the packages validated by continuous integration. Create it on `main`
(`gh release create <version> --target main`): the publication refuses a release whose tag is not on `main` and
publishes nothing, the release and its tag then have to be deleted and created again on `main`.

## Licence

EUPL-1.2, see [LICENSE](https://licenses.nuget.org/EUPL-1.2).
