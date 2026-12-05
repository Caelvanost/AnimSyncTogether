# Roadmap

Les éléments sont classés selon leur origine. Une suggestion n'est pas une exigence utilisateur tant qu'elle n'a pas été validée.

## Priorité immédiate — demandes explicites

### R-001 — Valider la couche générique v0.12+/v0.13 à deux clients

**Origine** : nécessaire pour poursuivre la généralisation demandée.

Critères :
- build Release réussi sur les deux postes ;
- mêmes règles déployées ;
- `GraphVarTx` sur l'émetteur et `GraphVarRx ... applied=true` sur le récepteur ;
- aucune régression Helmet Toggle ;
- `AnimTxInput/AnimRxInput` dans le bon ordre ;
- logs des deux clients conservés.

État : **à faire**. La compilation v0.12.1 a été confirmée, mais aucun test runtime complet de la couche générique n'est disponible dans les sources accessibles.

### R-002 — Support Smooth Moveset

**Origine** : cible explicitement discutée pour la généralisation des animations custom.

Étapes :
1. collecter les `OARVarCandidate` dont le chemin source appartient à Smooth Moveset ;
2. distinguer variables custom et variables vanilla/STR-owned ;
3. identifier les éventuels événements custom non reproduits par STR ;
4. inspecter l'archive OAR/scripts si nécessaire ;
5. créer `config/Rules/SmoothMoveset.rules` ;
6. tester local -> proxy dans les deux directions ;
7. vérifier absence de jitter/double pilotage ;
8. comparer les `ClipSelection`.

État : **prévu, non implémenté**.

### R-003 — Étendre la compatibilité à d'autres animations custom

**Origine** : demande explicite de généralisation.

Principe : privilégier un profil `.rules`. N'ajouter du code C++ spécifique que si l'état nécessaire ne peut pas être exprimé par les directives existantes.

Critère : une compatibilité n'est annoncée que si elle a été testée à deux clients.

## Publication

### R-004 — Publication Nexus Mods

**Origine** : un draft de page/description et des visuels ont été préparés dans les échanges.

État : **préparation effectuée ; publication publique non confirmée dans les sources accessibles**.

Avant publication d'une nouvelle version :
- test de non-régression ;
- version cohérente ;
- CHANGELOG à jour ;
- archive Vortex vérifiée ;
- requirements exacts ;
- mention Beta tant que le moteur générique n'est pas stabilisé.

## Suggestions techniques — non demandées explicitement

### S-001 — Tests automatisés du parser de règles
Tester doublons, conflits de type, commentaires, lignes invalides.

### S-002 — Tests de sérialisation du protocole
Tester version, type de message, limites des champs, valeurs bool/int/float et rejet des paquets invalides.

### S-003 — CI Windows
Ajouter un workflow qui configure vcpkg et compile Release. À valider avant implémentation car cela ajoute de la maintenance externe.

### S-004 — Parser JSON robuste pour la découverte OAR
Remplacer la recherche textuelle de `"graphVariable"` si des faux positifs/échappements apparaissent.

### S-005 — Diagnostic explicite des incompatibilités de protocole
Aujourd'hui les paquets dont la version/taille diffère sont simplement ignorés. Un diagnostic pourrait faciliter les erreurs de version entre clients.

### S-006 — Hot reload des profils
Actuellement `SyncRules::Initialize()` ne charge qu'une fois. Un reload explicite pourrait accélérer le développement des profils.

### S-007 — Support d'événements à payload sémantique
Le champ est transporté mais ignoré à la réception. À concevoir seulement si un mod cible en a besoin.

## Reporté / abandonné

- Détection heuristique de proxies : abandonnée.
- Injection `HT_NPCSpellMonitor` : abandonnée.
- Replay des outputs `AnimObject*` : abandonné.
- Auto-sync de toutes les variables OAR : rejeté.
- Streaming réseau de fichiers HKX : hors stratégie actuelle.
