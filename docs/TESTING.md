# Stratégie de test

## État de l'automatisation

À la date de mise à jour :
- aucune suite de tests unitaires n'est présente dans CMake ;
- aucun workflow CI n'est visible dans le dépôt ;
- la validation repose sur compilation Release et tests manuels à deux clients.

Ne jamais présenter un scénario ci-dessous comme réussi sans preuve d'exécution.

## Matrice de référence

Environnement historique principal :
- Skyrim 1.6.1170 ;
- STR ;
- SKSE ;
- STRPM 0.8.2+ ;
- OAR ;
- deux clients dans la même cellule.

## T-001 — Build Release

```powershell
.\build_release.bat
```

Attendu :
- configuration CMake sans erreur ;
- compilation sans erreur ;
- DLL sous `build/package/SKSE/Plugins` ;
- archive `dist/AnimSyncTogether-vX.Y.Z.zip`.

Résultat connu :
- v0.12.1 : **réussi**, confirmé par l'utilisateur après correction du most vexing parse.
- v0.13.0 : **non exécuté au moment de la restructuration**.

## T-002 — Initialisation des règles

Au démarrage, vérifier :
```text
SyncRules: loading profile='HelmetToggle2' ...
SyncRules: initialized profiles=... events=... graphVariables=...
```

Le profil packagé doit au minimum fournir deux events et deux variables GPMA si présent.

## T-003 — Transport générique d'une variable

Déclencher une animation qui provoque un changement d'une variable profilée.

Émetteur :
```text
GraphVarTx name='...' type=... value=...
```

Récepteur :
```text
GraphVarRx ... name='...' type=... value=... applied=true
```

Vérifier que la variable n'est pas renvoyée en boucle si elle reste inchangée.

État : **à valider sur v0.12+/0.13**.

## T-004 — Event custom profilé

Émetteur :
```text
AnimInput ... event='X' result=true tracked=true
AnimTxInput event='X'
```

Récepteur :
```text
AnimRxInput ... event='X' replay=true result=true
```

L'événement doit arriver après les variables envoyées juste avant lui.

État : Helmet Toggle historique validé ; moteur générique à revalider.

## T-005 — Non-régression Helmet Toggle

Sur Player1 puis Player2 :
1. enlever casque ;
2. remettre casque ;
3. enlever/remettre capuche si disponible ;
4. observer l'autre client.

Attendu :
- animation visible des deux côtés ;
- bonnes durées/replacements ;
- pas de casque résiduel en main ;
- pas de double animation.

Logs utiles :
```text
GPMAStateTx
GraphVarTx
GPMAStateApply
GraphVarRx
AnimRxInput
ClipSelection
GPMAStateAutoReset
GPMAHelmetMarkerCleanup
```

Résultat historique :
- v0.11.4 : **réussi** ; utilisateur confirme que le reliquat de casque a disparu.

## T-006 — Cleanup tardif Helmet Toggle

Cas où le marker est recréé après le stop.

Attendu possible :
```text
GPMAHelmetMarkerCleanup ... removed=1 remaining=false reason='late AnimObjectHelmetInvisible after GPMA stop'
```

Validé historiquement en v0.11.4.

## T-007 — Discovery OAR

Au démarrage :
```text
OARVarDiscovery: configs=<n> uniqueGraphVariables=<n>
OARVarCandidate name='...' profiled=<true|false> source='...'
```

Vérifier qu'aucune variable candidate n'est automatiquement ajoutée aux règles.

## T-008 — Smooth Moveset discovery

Avec Smooth Moveset installé :
1. lancer les deux clients ;
2. collecter les lignes `OARVarCandidate` dont le chemin source appartient au mod ;
3. effectuer les transitions/mouvements pertinents ;
4. ne pas conclure à un support tant qu'un profil n'est pas créé/testé.

État : à faire.

## T-009 — Version mismatched

Test négatif optionnel :
- clients sur deux versions de protocole différentes.

Attendu actuel : paquets incompatibles ignorés ; aucune garantie de diagnostic clair.

Ce scénario documente une limitation et ne doit pas être utilisé en production.

## Ancien test v0.9 conservé

Le test v0.9 comparait `ClipSelection` local/proxy pour déterminer si le proxy restait sur `GPMAOffsetAnimation` ou sélectionnait le replacement Helmet Toggle. Ce diagnostic a conduit à la découverte du manque de `iGPMAAnimationType`.

La logique de comparaison reste pertinente :
- même replacement + même durée : sélection OAR probablement correcte ;
- replacement différent : état/conditions divergent ;
- même replacement mais rendu différent : chercher plus tard dans la playback/pose/scene graph.

## Critères avant publication

Minimum :
- build Release ;
- test deux clients ;
- non-régression des compatibilités annoncées ;
- même version sur les clients ;
- logs exempts d'erreur répétée liée au changement ;
- documentation/changelog/version cohérents.

Pour une compatibilité nouvellement annoncée :
- test dans les deux directions ;
- cas d'activation et de retour à l'état normal ;
- absence de double pilotage visible.
