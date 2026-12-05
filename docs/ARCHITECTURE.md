# Architecture technique

## Vue d'ensemble

AnimSync Together est un plugin SKSE en C++23 construit avec CommonLibSSE-NG. Il intercepte des entrées/sorties du graphe d'animation du joueur, sélectionne uniquement l'état explicitement profilé, le transporte via STRPluginMessagingAPI (STRPM), résout le proxy distant puis reproduit cet état sur le game thread.

```mermaid
flowchart LR
    A[PlayerCharacter local] --> B[AnimationInputProbe]
    B --> C[GraphVariableSync]
    C --> D[STRPMClient]
    B --> D
    D -->|reliable + ordered| E[STRPluginMessagingAPI]
    E --> F[STRPMClient distant]
    F --> G[ProxyResolver]
    G --> H[RE::Actor proxy]
    F --> I[SetGraphVariable*]
    I --> J[OAR ClearConditionStateData]
    J --> K[NotifyAnimationGraph]
    K --> L[OAR sélectionne le replacement]
    H --> M[AnimationProbe]
    M --> N[Diagnostics / cleanup Helmet Toggle]
```

## Arborescence technique

- `src/main.cpp` : bootstrap SKSE, logging et cycle d'initialisation.
- `src/AnimationInputProbe.cpp` : hook des inputs `PlayerCharacter::NotifyAnimationGraph`.
- `src/GraphVariableSync.cpp` : capture/déduplication des variables profilées.
- `src/STRPMClient.cpp` : transport, sérialisation, réception, résolution de proxies et replay.
- `src/AnimationProbe.cpp` : sink des outputs de graphe local/proxy et compatibilité Helmet Toggle.
- `src/AnimationClipProbe.cpp` : diagnostic `hkbClipGenerator::Activate` et sélection OAR.
- `src/OARClient.cpp` : chargement de l'API Animations OAR v1.
- `src/SyncRules.cpp` : chargement des profils `.rules` et découverte diagnostique OAR.
- `src/STRPMApi.cpp` : loader local des interfaces STRPM.
- `include/AnimSyncTogether/*.h` : interfaces des composants.
- `include/STRPluginMessagingAPI/STRPluginMessagingAPI.h` : API client STRPM vendored.
- `config/Rules/` : profils packagés.
- `build_release.bat` / `CMakeLists.txt` : build et packaging.

## Cycle de vie

`SKSEPluginLoad` :
1. initialise SKSE ;
2. installe le logger `AnimSyncTogether.log` ;
3. enregistre `OnSKSEMessage`.

Sur `kDataLoaded`, `kPostLoadGame` ou `kNewGame`, `InstallRuntime` :
1. initialise `SyncRules` une seule fois ;
2. reset le cache `GraphVariableSync` ;
3. installe les hooks clip et input s'ils ne le sont pas déjà ;
4. initialise STRPM si nécessaire ;
5. attache `AnimationProbe` au joueur local.

Conséquence : les règles ne sont pas hot-reloadées. Une modification de `.rules` nécessite actuellement un redémarrage du jeu.

## SyncRules

Symboles :
- `AnimSyncTogether::SyncRules`
- `GraphVariableType`
- `GraphVariableRule`

Répertoire runtime :
`Data/SKSE/Plugins/AnimSyncTogether/Rules`.

Directives supportées :
- `event <name>`
- `bool <name>`
- `int <name>`
- `float <name>`

Les doublons identiques sont ignorés. Un conflit de type pour la même variable est journalisé et la nouvelle déclaration est ignorée.

Sans profil externe, `AddBuiltInHelmetFallback()` active le profil Helmet Toggle minimal.

### Découverte OAR

`DiscoverOARGraphVariables()` parcourt deux racines :
- `Data/meshes/OpenAnimationReplacer`
- `Data/meshes/actors/character/animations/OpenAnimationReplacer`

Il cherche textuellement la clé `"graphVariable"` dans les `config.json`. Ce n'est pas un parseur JSON complet. Le résultat est uniquement loggé comme candidat.

## Capture locale

`AnimationInputProbe::Install()` remplace le vfunc 0x1 de `RE::VTABLE_PlayerCharacter[3]` et chaîne l'implémentation courante.

À chaque input :
1. `GraphVariableSync::CaptureAndSend(holder)` lit toutes les variables profilées ;
2. seules les valeurs nouvelles/changées sont envoyées ;
3. si l'événement est profilé, le probe OAR est armé ;
4. l'original `NotifyAnimationGraph` est appelé ;
5. l'événement n'est envoyé que si l'original a retourné `true`.

Helmet Toggle conserve en plus un chemin redondant historique qui embarque `iGPMAAnimationType` et `iGPMAOffsetType` dans le paquet événement.

## Déduplication des variables

`GraphVariableSync::lastValues_` stocke la dernière valeur transmise par nom.

- bool : égalité exacte ;
- int : égalité exacte ;
- float : différence > `0.0001F`.

Le cache est reset lors de `InstallRuntime`, notamment après chargement/nouvelle partie.

## Transport STRPM

Canal :
`caelvanost.animsynctogether.anim.v1`.

Version paquet actuelle :
`kSyncPacketVersion = 3`.

Flags :
`kMessageReliable | kMessageOrdered`.

Destination :
`TargetKind::kAllPlayers`.

Boucle locale : le flag `kMessageAllowLoopback` n'est pas demandé.

### Structure interne

`SyncPacket` contient :
- `version` ;
- `kind` : `kAnimationEvent` ou `kGraphVariable` ;
- `stateFlags` ;
- type/valeurs de variable ;
- état GPMA historique ;
- `tag[64]` ;
- `payload[128]`.

`CopyField` tronque à la taille du champ moins un octet pour le NUL. Il n'existe pas actuellement d'erreur explicite si un nom dépasse cette taille.

Le `payload` est transporté mais `ApplyAnimationMessage` l'ignore actuellement. Les événements nécessitant un payload sémantique ne sont donc pas encore supportés.

## Réception et game thread

Les callbacks STRPM ne mutent jamais directement Skyrim.

- `OnSyncMessage` valide taille/version et copie les champs.
- `QueueAnimationMessage` / `QueueGraphVariableMessage` utilisent `SKSE::TaskInterface`.
- Les opérations RE réelles se font dans `Apply*Message`.

Même principe pour les callbacks de mapping proxy.

## Identité distante

`STRPMClient` maintient deux caches locaux :
- `connectionToFormID_` ;
- `formIDToConnection_`.

Ils reflètent les événements de `ProxyResolverInterface` :
- `kAdded` ;
- `kUpdated` ;
- `kRemoved` ;
- `kCleared`.

Le FormID n'est jamais utilisé comme identité réseau persistante.

## Replay distant

Pour un `GraphVariable` :
1. vérifier que nom+type existent dans les règles locales ;
2. résoudre le sender `ConnectionID` via ProxyResolver ;
3. lookup du `RE::Actor` ;
4. `SetGraphVariableBool/Int/Float` ;
5. si succès, `OARClient::ClearConditionStateData(actor)`.

Pour un `AnimationEvent` :
1. vérifier que le tag est profilé localement ;
2. résoudre le proxy ;
3. appliquer l'état GPMA embarqué si `OffsetGPMA` ;
4. clear du cache OAR ;
5. `NotifyAnimationGraph(tag)` ;
6. reset GPMA après `OffsetGPMAStop`.

Les deux clients doivent donc avoir des règles compatibles.

## Diagnostics OAR

`AnimationClipProbe` hooke `hkbClipGenerator::Activate` vfunc 0x4 après les hooks déjà présents.

`ArmActor` ouvre une fenêtre de 1500 ms. Les activations loggent :
- binding avant/après ;
- nom de clip ;
- durée ;
- replacement OAR ;
- mod/submod/path/variant.

Extraction acteur :
`SKSE::stl::adjust_pointer<RE::BShkbAnimationGraph>(character, -0xC0)`, puis `holder`.

Cette technique est dépendante des structures CommonLib/runtime et doit être retestée lors d'un changement majeur de CommonLib ou Skyrim.

## AnimationProbe et Helmet Toggle

`AnimationProbe` est un `BSTEventSink<BSAnimationGraphEvent>`.

Les outputs sont diagnostics uniquement. Ils ne sont jamais retransmis.

Compatibilité spécifique :
- `AnimObjLoad(AnimObjectGPMA)` démarre une nouvelle séquence ;
- output `OffsetGPMAStop` sur proxy : reset `iGPMAAnimationType`, marque la séquence arrêtée ;
- cleanup asynchrone du node `AnimObjectHelmetInvisible` ;
- si le node est recréé par un `AnimObjLoad/Draw` tardif après stop, nouvelle suppression.

La suppression parcourt au maximum quatre copies du node.

## OARClient

Charge dynamiquement `OpenAnimationReplacer.dll` et l'export `RequestPluginAPI_Animations`.

API utilisée :
- `GetCurrentReplacementAnimationInfo` ;
- `ClearConditionStateData(RE::TESObjectREFR*)`.

`attemptedLoad_` empêche actuellement une nouvelle tentative après un premier échec de chargement.

## Dépendances

Build :
- CMake >= 3.24 ;
- C++23 ;
- CommonLibSSE-NG flatrim via vcpkg.

Runtime cœur :
- SKSE ;
- Skyrim Together Reborn ;
- STRPluginMessagingAPI v0.8.2+.

Optionnel selon fonctionnalités :
- Open Animation Replacer ;
- dépendances du mod d'animation ciblé.

Voir [REQUIREMENTS.md](REQUIREMENTS.md) et [DEVELOPMENT.md](DEVELOPMENT.md).

## Points d'extension

Le point d'extension privilégié est un profil `.rules`, pas un hardcode C++.

Ajouter du code spécifique uniquement si :
- le mod nécessite un état non représentable par les directives actuelles ;
- un cleanup runtime est indispensable ;
- la limitation est documentée et testée.

## Persistance

AnimSync ne possède pas de persistance savegame propre. Les états en mémoire sont reconstruits au runtime :
- règles chargées au premier init ;
- mappings fournis par STRPM ;
- cache de variables reset aux événements de cycle de jeu ;
- états de probes purement temporaires.
