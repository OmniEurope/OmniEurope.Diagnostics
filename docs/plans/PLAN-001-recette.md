<!-- SPDX-License-Identifier: EUPL-1.2 -->
# PLAN-001 : Recette

> Fichier de recette : tout ce qui a été demandé et n'est pas terminé, ligne par ligne, avec son état.
> États : `[ ]` à faire, `[~]` en cours, `[x]` fait (avec sa preuve), `[!]` bloqué ou décision attendue.
> Créé le 2026-12-03.

## Recette

| # | État | Élément | Preuve ou raison |
|---|---|---|---|
| 1 | [x] | Prouver que le test `TheRulesPage_LetsTheAntiforgeryTokenKeepTheCacheHeaders_WithoutAWarning` échoue sans la correction des en-têtes de cache (retour temporaire à `no-store` seul). | 2026-12-03 : avec `no-store` seul, le test échoue (`DefaultAntiforgery[8]` capturé, 1/1 en échec) ; correctif restauré, 1/1 réussi. |
| 2 | [x] | Remplacer l'attente à l'horloge réelle de `OmniLogsViewHarness.Settle` (`Thread.Sleep(20)`, trois lectures identiques) par une attente sur l'état attendu, pour supprimer un risque d'intermittence sur une machine chargée. | 2026-12-03 : `Settle` remplacé par `PressAsync`/`SearchAsync`, qui attendent la fin du gestionnaire (`ClickAsync`/`SubmitAsync`) ; plus aucun `Thread.Sleep` dans les tests ; classe `OmniLogsViewHostTests` 9/9 sur 5 exécutions. |
| 3 | [!] | Boîte de dialogue d'enregistrement Windows de l'export, jamais observée sur une vraie application MAUI. | Exige de piloter une fenêtre native du bureau, ce que les vérifications automatisées de ce dépôt ne font pas. Options : (a) l'utilisateur l'observe une fois sur l'exemple MAUI ; (b) laisser non observé et le noter dans PLAN-004 (recommandé tant qu'aucun défaut n'est signalé). |
| 4 | [!] | Accès aux pages de diagnostic depuis un front WebAssembly authentifié par JWT (pont ticket puis cookie) et vues WebAssembly. | Reporté par l'utilisateur le 2026-11-17. Options : (a) planifier maintenant dans un plan numéroté ; (b) garder reporté (recommandé, aucune demande nouvelle). |
| 5 | [!] | Lecture des journaux par blocs loués, extraction des règles de la vue des journaux, messages de règles neutres. | Déclarés hors périmètre le 2026-11-17. Options : (a) en faire un plan numéroté ; (b) les garder hors périmètre (recommandé). |
