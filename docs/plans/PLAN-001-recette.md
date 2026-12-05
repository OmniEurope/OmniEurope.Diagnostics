<!-- SPDX-License-Identifier: EUPL-1.2 -->
# PLAN-001 : Recette

> Fichier de recette : tout ce qui a été demandé et n'est pas terminé, ligne par ligne, avec son état.
> États : `[ ]` à faire, `[~]` en cours, `[x]` fait (avec sa preuve), `[!]` bloqué, `[?]` décision de l'utilisateur attendue (options et recommandation sur la ligne).
> Créé le 2026-12-03.

## Recette

| # | État | Élément | Preuve ou raison |
|---|---|---|---|
| 1 | [x] | Prouver que le test `TheRulesPage_LetsTheAntiforgeryTokenKeepTheCacheHeaders_WithoutAWarning` échoue sans la correction des en-têtes de cache (retour temporaire à `no-store` seul). | 2026-12-03 : avec `no-store` seul, le test échoue (`DefaultAntiforgery[8]` capturé, 1/1 en échec) ; correctif restauré, 1/1 réussi. |
| 2 | [x] | Remplacer l'attente à l'horloge réelle de `OmniLogsViewHarness.Settle` (`Thread.Sleep(20)`, trois lectures identiques) par une attente sur l'état attendu, pour supprimer un risque d'intermittence sur une machine chargée. | 2026-12-03 : `Settle` remplacé par `PressAsync`/`SearchAsync`, qui attendent la fin du gestionnaire (`ClickAsync`/`SubmitAsync`) ; plus aucun `Thread.Sleep` dans les tests ; classe `OmniLogsViewHostTests` 9/9 sur 5 exécutions. |
| 3 | [x] | Boîte de dialogue d'enregistrement Windows de l'export, jamais observée sur une vraie application MAUI. | 2026-12-06 : décision (b), laissé non observé ; PLAN-004 le note déjà (« Not yet observed: the Windows save dialog of the export »). Ligne close. |
| 4 | [x] | Accès aux pages de diagnostic depuis un front WebAssembly authentifié par JWT (pont ticket puis cookie) et vues WebAssembly. | 2026-12-06 : décision (b), reste reporté (report de l'utilisateur du 2026-11-17, aucune demande nouvelle). Ligne close. |
| 5 | [x] | Lecture des journaux par blocs loués, extraction des règles de la vue des journaux, messages de règles neutres. | 2026-12-06 : décision (b), reste hors périmètre (décision du 2026-11-17). Ligne close. |
| 6 | [x] | Mettre la copie du modèle de balayage du dépôt (`tests/OmniEurope.Diagnostics.Tests/RepositoryScan.cs`) au niveau du modèle courant : ignorer aussi les dossiers de travail de pipeline et les extractions imbriquées sous `.claude/worktrees`. | 2026-12-03 : version 3, contrôle des règles mécanisées sans constat STD-KITCOPY. |
| 7 | [?] | Sept blocs `catch` sans corps signalés par le contrôle des règles mécanisées : `OmniLogsView.razor.cs:130` et `:162` (annulation), `LogFileWriter.cs:228` et `:240` (purge au mieux), `LogChangeWatcher.cs:173` (abonné en échec), `RequestPerformanceRecorder.cs:303` (signal déjà levé), `RecorderChangeSignalTests.cs:65` (arrêt du test). Tous sont voulus et commentés. | Décision attendue. Options : (a) inscrire chaque cas comme exception motivée dans `.config/verify-rules.json` (recommandé : ces erreurs sont attendues et sans action possible) ; (b) réécrire chaque cas pour ne plus avaler l'exception (journalisation, `Interlocked` au lieu du sémaphore), au prix d'un changement de comportement à tester. |
| 8 | [~] | Le filtrage des liens symboliques par les pages de journaux (`LogsEndpointTests.ASymbolicLink_IsNeitherListedNorDownloaded`) n'est prouvé que par le job CI Linux ; le job Windows ne lance que les tests MAUI, et un poste Windows sans mode développeur ignore le test. | 2026-12-06 : décision (a). Le job CI Windows construit les tests de la bibliothèque (net11.0), lance ce seul test et échoue s'il n'est pas passé (un test ignoré compte comme non passé) ; filtre vérifié en local (1 test sélectionné, ignoré sur ce poste sans le droit de créer des liens). Reste à observer le premier passage vert sur GitHub. |
