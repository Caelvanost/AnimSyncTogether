# Protocole AnimSync Together

## Frontière d'identité

AnimSync ne découvre pas les proxies STR.

STRPluginMessagingAPI fournit :
- l'identité réseau `ConnectionID` ;
- `ProxyResolverInterface::resolve(ConnectionID, ProxyFormID*)` ;
- les événements de cycle de vie des mappings.

Un `ProxyFormID` est local au client. Il ne doit jamais être envoyé comme identifiant global.

## Canal

```text
caelvanost.animsynctogether.anim.v1
```

Flags :
```text
kMessageReliable | kMessageOrdered
```

Target :
```text
kAllPlayers
```

Loopback n'est pas demandé.

## Version de paquet

Version actuelle :
```text
3
```

Le callback rejette les messages dont :
- `message->size != sizeof(SyncPacket)` ;
- `packet->version != 3`.

Il n'y a pas actuellement de négociation de protocole.

## Types de message

```cpp
enum class SyncPacketKind : std::uint32_t
{
    kAnimationEvent = 1,
    kGraphVariable = 2
};
```

Les deux types utilisent le même canal pour préserver l'ordre.

## Structure logique

```text
version
kind
stateFlags
graphVariableType
gpmaAnimationType
gpmaOffsetType
graphVariableInt
graphVariableFloat
graphVariableBool
tag[64]
payload[128]
```

`tag` transporte :
- le nom de l'événement ;
- ou le nom de la variable.

`payload` existe pour les événements mais n'est pas appliqué actuellement à la réception.

## GraphVariable

Types :
- 1 = bool ;
- 2 = int ;
- 3 = float.

Émission :
1. lire les variables explicitement profilées avant un input PlayerCharacter ;
2. comparer à la dernière valeur envoyée ;
3. envoyer uniquement les changements.

Réception :
1. vérifier nom+type contre les règles locales ;
2. résoudre sender -> proxy ;
3. appliquer via `SetGraphVariable*` ;
4. clear du cache OAR si succès.

## AnimationEvent

Émission :
- uniquement si l'événement est profilé ;
- uniquement si l'original `NotifyAnimationGraph` retourne `true`.

Réception :
- vérifier que l'événement existe dans les règles locales ;
- résoudre le proxy ;
- appliquer l'état GPMA embarqué si nécessaire ;
- clear cache OAR ;
- `NotifyAnimationGraph(tag)`.

## Compatibilité GPMA historique

Les bits :
- bit 0 : `iGPMAAnimationType` présent ;
- bit 1 : `iGPMAOffsetType` présent.

Cette redondance est conservée pendant la transition du chemin Helmet Toggle vers le transport générique.

## Threading

Callbacks :
- `OnSyncMessage` ;
- `OnProxyMappingChanged`.

Ils copient uniquement les données puis planifient :
- `QueueAnimationMessage` ;
- `QueueGraphVariableMessage` ;
- `QueueMappingEvent`.

Les lookup/mutations RE sont effectués dans la tâche SKSE.

## Cycle des mappings

- `kAdded` : enregistrer les deux maps et attacher le sink au proxy.
- `kUpdated` : détacher ancien FormID si changé, remplacer, attacher nouveau.
- `kRemoved` : détacher et effacer.
- `kCleared` : détacher tous les proxies et vider les caches.

## Limitations actuelles

- pas de négociation de version ;
- taille fixe et troncature possible des strings ;
- payload ignoré ;
- pas de token de déduplication applicatif explicite ; l'ordre/fiabilité est délégué à STRPM ;
- règles doivent être compatibles sur les clients.

## Évolution historique

### v0.1–0.2
Diagnostics locaux puis expérimentation de découverte heuristique. Abandonnée.

### v0.3
ProxyResolver STRPM devient la source de vérité pour les proxies.

### v0.4–0.7
Transport des événements, découverte du fait que les outputs ne sont pas rejouables, hook des vrais inputs.

### v0.8–0.10
Diagnostic Helmet Toggle/OAR, spell NPC expérimental puis API OAR.

### v0.11
Synchronisation de l'état GPMA et correctifs de cleanup.

### v0.12
Protocole paquet v3 et généralisation `GraphVariable` + `AnimationEvent`.

Voir [DECISIONS.md](DECISIONS.md) pour les choix associés.
