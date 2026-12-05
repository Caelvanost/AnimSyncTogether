# Guide de développement

## Prérequis

Environnement connu comme fonctionnel :
- Windows ;
- Visual Studio 18 Community (2026) ;
- MSVC 14.51.36231 ;
- Windows SDK 10.0.26100 ;
- CMake >= 3.24 ;
- vcpkg ;
- CommonLibSSE-NG flatrim 3.5.3 observé dans le build ;
- Git.

Le manifeste déclare `commonlibsse-ng-flatrim` sans pinner directement 3.5.3 ; la version réellement résolue dépend des baselines vcpkg de `vcpkg-configuration.json`.

## Runtime de test connu

- Skyrim SE/AE 1.6.1170 ;
- SKSE compatible ;
- Skyrim Together Reborn ;
- STRPluginMessagingAPI v0.8.2 ou plus récent ;
- OAR pour les fonctions OAR ;
- Vortex utilisé dans le workflow de test.

Les dépendances supplémentaires dépendent du mod d'animation testé.

## Cloner / reprendre

```powershell
git clone https://github.com/Caelvanost/AnimSyncTogether.git
cd AnimSyncTogether
git status
```

Avant toute modification, lire [../AGENTS.md](../AGENTS.md).

## vcpkg

Le poste de référence a utilisé `C:\dev\vcpkg`.

Si `VCPKG_ROOT` n'est pas déjà défini :

```powershell
$env:VCPKG_ROOT = 'C:\dev\vcpkg'
```

`build_release.bat` sait aussi rechercher vcpkg sous quelques emplacements standards, mais `C:\dev\vcpkg` n'en fait pas partie ; sur le poste de référence la variable d'environnement était donc disponible.

## Build Release

Workflow utilisateur habituel :

```powershell
git pull
.\build_release.bat
```

Le script :
1. configure CMake avec le toolchain vcpkg ;
2. compile Release ;
3. vérifie la présence de `AnimSyncTogether.dll` packagée ;
4. crée une archive Vortex.

Sortie attendue pour la version courante :
```text
dist\AnimSyncTogether-v0.13.0.zip
```

Le package contient :
- `SKSE/Plugins/AnimSyncTogether.dll` ;
- `SKSE/Plugins/AnimSyncTogether/Rules/*`.

## Build manuel

Équivalent approximatif :

```powershell
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE="$env:VCPKG_ROOT\scripts\buildsystems\vcpkg.cmake"
cmake --build build --config Release
```

## Installation de test

Installer l'archive avec Vortex sur les deux clients.

Important :
- même version AnimSync ;
- mêmes profils `.rules` ;
- mêmes mods d'animation concernés autant que possible.

## Logs

Chemin :
```text
Documents\My Games\Skyrim Special Edition\SKSE\AnimSyncTogether.log
```

Pour un diagnostic multijoueur, collecter les deux logs de la même session et noter quel client a déclenché l'action.

## Ajouter une compatibilité

1. Lancer le jeu avec le mod installé.
2. Lire `OARVarCandidate`.
3. Vérifier les configs/scripts du mod.
4. Identifier les variables custom seulement.
5. Identifier les inputs custom non gérés par STR.
6. Créer `config/Rules/<Mod>.rules`.
7. Rebuild pour empaqueter le profil.
8. Tester à deux clients.

Exemple :
```text
event CustomEvent
int iCustomMode
bool bCustomState
float fCustomBlend
```

## Débogage

Ordre conseillé :
1. `SyncRules` : profil chargé ?
2. `GraphVarTx` : valeur capturée ?
3. `GraphVarRx` : valeur appliquée ?
4. `AnimInput` : événement local accepté ?
5. `AnimTxInput` : envoyé ?
6. `AnimRxInput` : résolu/rejoué ?
7. `ClipSelection` : OAR a choisi quoi ?
8. outputs `AnimEvent` : le graphe distant poursuit-il la séquence ?

Ne pas corriger un problème d'identité en scannant les acteurs : inspecter STRPM/ProxyResolver.

## Secrets et fichiers locaux

Ne jamais commiter :
- tokens GitHub/Nexus ;
- cookies/session ChatGPT ;
- config d'auth Codex ;
- fichiers `.env` contenant des secrets ;
- clés/certificats privés.

Voir `.gitignore`.

## Publication

Avant release :
- version cohérente partout ;
- build réussi ;
- tests pertinents réellement exécutés ;
- CHANGELOG/README/STATUS/HANDOVER à jour ;
- archive inspectée ;
- si protocole change, tous les clients doivent être mis à jour ensemble.
