# Conventions de développement

## Langue

- Documentation interne : français par défaut.
- Identifiants techniques, symboles C++, logs et noms d'API : conserver leur langue/original.
- README public : l'anglais est la convention existante du projet.

## C++

- Standard : C++23.
- Namespace : `AnimSyncTogether`.
- Interfaces publiques sous `include/AnimSyncTogether`.
- Implémentations sous `src/`.
- Préférer RAII, types STL et `std::string_view` pour les vues non possédées.
- Éviter les dépendances nouvelles sans besoin concret.
- Respecter `/W4 /permissive- /utf-8`.
- Ne pas contourner les abstractions STRPM/RE avec des heuristiques fragiles.

## Threading

Un callback réseau ne doit pas toucher aux objets Skyrim sans passage par `SKSE::TaskInterface`.

Copier les données nécessaires avant d'enregistrer la tâche.

## Logging

Les marqueurs de log font partie de l'outillage de test. Éviter de les renommer sans nécessité.

Principaux préfixes :
- `AnimInput`, `AnimTxInput`, `AnimRxInput` ;
- `GraphVarTx`, `GraphVarRx` ;
- `ClipProbeArm`, `ClipSelection` ;
- `OARVarDiscovery`, `OARVarCandidate` ;
- `GPMAState*`, `GPMAHelmetMarkerCleanup`.

Un log de réception doit si possible inclure sender, FormID proxy, acteur, nom de donnée et résultat.

## Profils de règles

- Un profil = un mod/compatibilité logique autant que possible.
- Ne déclarer que l'état réellement nécessaire.
- Ne pas déclarer une variable vanilla simplement parce qu'elle apparaît dans un config OAR.
- Commenter les règles non évidentes.
- En cas de conflit de type, corriger le profil plutôt que modifier le parser pour accepter l'ambiguïté.

## Versioning

Règle permanente utilisateur :
- bugfix : PATCH +1 ;
- feature mineure : PATCH +1 ;
- changement structurel conséquent : MINOR +1 et PATCH = 0.

Mettre à jour ensemble :
- `include/AnimSyncTogether/Version.h` ;
- `CMakeLists.txt` ;
- `vcpkg.json` ;
- `build_release.bat` ;
- `README.md` ;
- `CHANGELOG.md` ;
- docs STATUS/HANDOVER lorsque pertinent.

## Git

- Dépôt : `Caelvanost/AnimSyncTogether`.
- Branche habituelle : `main`.
- Consigne permanente : publier les changements du projet sur son dépôt.
- Commits courts et descriptifs ; l'historique existant préfère des messages impératifs ciblés.
- Pas de force-push.
- Pas de réécriture d'historique.
- Préserver les travaux locaux ; vérifier `git status` avant pull/commit.
- Si l'agent n'a pas accès au dépôt local, l'indiquer.

## Structure

Ne pas réorganiser le code sans bénéfice technique. La structure `include/`, `src/`, `config/Rules/` est fonctionnelle.

Les connaissances et processus vont sous `docs/`, pas dans des commentaires C++ massifs.

## Erreurs et compatibilité

- Échec d'une API optionnelle OAR : logger et continuer lorsque possible.
- Échec STRPM cœur : ne pas inventer un fallback d'identité.
- Un output de graphe n'est pas un input.
- Ne pas masquer les paquets/règles invalides : journaliser les rejets utiles.

## Maintenabilité documentaire

Toute nouvelle connaissance durable doit être placée au bon endroit et référencée depuis INDEX si un nouveau document est créé.

Ne pas dupliquer la même explication longue dans MEMORY, ARCHITECTURE et HANDOVER : utiliser des liens.
