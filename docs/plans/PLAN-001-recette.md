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
| 3 | [?] | Boîte de dialogue d'enregistrement Windows de l'export, jamais observée sur une vraie application MAUI. | Exige de piloter une fenêtre native du bureau, ce que les vérifications automatisées de ce dépôt ne font pas. Options : (a) l'utilisateur l'observe une fois sur l'exemple MAUI ; (b) laisser non observé et le noter dans PLAN-004 (recommandé tant qu'aucun défaut n'est signalé). |
| 4 | [?] | Accès aux pages de diagnostic depuis un front WebAssembly authentifié par JWT (pont ticket puis cookie) et vues WebAssembly. | Reporté par l'utilisateur le 2026-11-17. Options : (a) planifier maintenant dans un plan numéroté ; (b) garder reporté (recommandé, aucune demande nouvelle). |
| 5 | [?] | Lecture des journaux par blocs loués, extraction des règles de la vue des journaux, messages de règles neutres. | Déclarés hors périmètre le 2026-11-17. Options : (a) en faire un plan numéroté ; (b) les garder hors périmètre (recommandé). |
| 6 | [x] | Mettre la copie du modèle de balayage du dépôt (`tests/OmniEurope.Diagnostics.Tests/RepositoryScan.cs`) au niveau du modèle courant : ignorer aussi les dossiers de travail de pipeline et les extractions imbriquées sous `.claude/worktrees`. | 2026-12-03 : version 3, contrôle des règles mécanisées sans constat STD-KITCOPY. |
| 7 | [?] | Sept blocs `catch` sans corps signalés par le contrôle des règles mécanisées : `OmniLogsView.razor.cs:130` et `:162` (annulation), `LogFileWriter.cs:228` et `:240` (purge au mieux), `LogChangeWatcher.cs:173` (abonné en échec), `RequestPerformanceRecorder.cs:303` (signal déjà levé), `RecorderChangeSignalTests.cs:65` (arrêt du test). Tous sont voulus et commentés. | Décision attendue. Options : (a) inscrire chaque cas comme exception motivée dans `.config/verify-rules.json` (recommandé : ces erreurs sont attendues et sans action possible) ; (b) réécrire chaque cas pour ne plus avaler l'exception (journalisation, `Interlocked` au lieu du sémaphore), au prix d'un changement de comportement à tester. |
| 8 | [?] | Le filtrage des liens symboliques par les pages de journaux (`LogsEndpointTests.ASymbolicLink_IsNeitherListedNorDownloaded`) n'est prouvé que par le job CI Linux ; le job Windows ne lance que les tests MAUI, et un poste Windows sans mode développeur ignore le test. | Décision attendue. Options : (a) ajouter au job CI Windows une étape qui construit les tests de la bibliothèque et lance ce test (recommandé : chemin de sécurité, quelques minutes de CI en plus) ; (b) s'en tenir à la preuve Linux, déjà inscrite dans `docs/tests/disabled-tests.md`. |
