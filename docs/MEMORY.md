# Mémoire persistante du projet

## But de ce document

Ce fichier conserve les connaissances nécessaires à la continuité d'AnimSync Together qui ne sont pas toutes déductibles du code. Il ne remplace ni l'architecture, ni les décisions, ni le statut courant.

Sources utilisées pour cette mémoire :
- historique Git du dépôt jusqu'au HEAD pré-restructuration `a432ec340f27...` ;
- code et documentation présents sur `main` ;
- historique de développement disponible dans le projet ChatGPT ;
- logs et résultats de tests rapportés pendant les sessions de développement.

Sources **non accessibles** lors de la restructuration :
- état Git local du poste utilisateur ;
- fichiers locaux non poussés ;
- mémoire locale Codex ou données privées d'une autre installation ;
- historique d'un assistant non exposé dans ce projet.

Ces absences doivent être vérifiées localement si elles deviennent pertinentes.

## Contexte et objectif

AnimSync Together est né du constat que Skyrim Together Reborn synchronise correctement une grande partie de la locomotion et du comportement natif, mais pas nécessairement l'état custom utilisé par les mods d'animation OAR.

Le principe validé n'est pas d'envoyer les fichiers HKX ni de forcer le clip distant. Il consiste à reproduire sur le proxy STR l'état qui a conduit le client local à choisir une animation :
1. variables de graphe custom ;
2. événement d'entrée custom si nécessaire ;
3. invalidation du cache de conditions OAR ;
4. OAR choisit localement le même remplacement sur le proxy.

## Environnement de validation connu

Environnement utilisé pendant les tests rapportés :
- Skyrim SE/AE 1.6.1170 ;
- Skyrim Together Reborn ;
- Vortex ;
- Open Animation Replacer 2.3.6 pendant les tests Helmet Toggle rapportés ;
- Visual Studio 18 / MSVC 14.51.36231 ;
- Windows SDK 10.0.26100 ;
- CommonLibSSE-NG flatrim 3.5.3 ;
- vcpkg connu à `C:\dev\vcpkg` sur le poste de référence.

Les deux personnages de test historiques sont Kahel (Player1) et Elir (Player2). Ces noms sont utiles pour lire les anciens logs mais ne doivent jamais servir à identifier techniquement un proxy.

## Frontière de responsabilité

STRPM est la source de vérité pour l'identité réseau et la résolution `ConnectionID -> FormID local du proxy`.

À ne jamais réintroduire :
- scan `RE::ProcessLists` ;
- heuristique de plage de FormID ;
- matching par nom d'acteur ;
- transmission d'un FormID comme identité globale.

AnimSync est responsable de l'état d'animation custom. Les systèmes d'affichage d'équipement (IED/DAV) restent hors périmètre général. La suppression de `AnimObjectHelmetInvisible` est une exception de compatibilité Helmet Toggle, car ce marqueur était généré par la séquence d'animation distante et provoquait un état visuel persistant.

## Enseignements Helmet Toggle 2

L'analyse de Helmet Toggle 2 v3.6.1 a établi que les remplacements OAR de casque ne reposent pas sur une condition `IsPlayer`. Le sélecteur principal est `iGPMAAnimationType`.

Valeurs observées/documentées :
- 1 : Helmet Equip ;
- 2 : Helmet Unequip ;
- 3 : Dialogue Unequip / variantes assises ;
- 4 : Dialogue Equip ;
- 5 : Hood Equip ;
- 6 : Hood Unequip ;
- 7 : Mask Equip ;
- 8 : Mask Unequip ;
- 9 : Hat Equip ;
- 10 : Hat Unequip ;
- 11 : Face Mask Equip ;
- 12 : Face Mask Unequip.

Helmet Toggle écrit le type avant `OffsetGPMA`, puis en fin de séquence envoie `OffsetGPMAStop` avant de remettre les variables à zéro. L'ordre est important.

Le profil courant ne synchronise explicitement que :
```text
event OffsetGPMA
event OffsetGPMAStop
int iGPMAAnimationType
int iGPMAOffsetType
```

## Approches rejetées et raisons

### v0.2 — détection heuristique de proxies
Rejetée après intégration STRPM. Fragile, localement ambiguë et duplique une responsabilité réseau existante.

### v0.5 — rejouer `AnimObjectUnequip`
Rejetée. `NotifyAnimationGraph("AnimObjectUnequip")` retourne `false` : c'est un output/downstream, pas le vrai input.

### v0.8 — injecter `HT_NPCSpellMonitor`
Insuffisant et potentiellement conflictuel. Le proxy pouvait exécuter la logique NPC de Helmet Toggle en parallèle de la séquence réseau, avec stop précoce. Supprimé en v0.11.1.

### v0.9 — dépendre de headers Havok internes absents
L'approche initiale de traversal détaillé ne compilait pas avec le port CommonLib flatrim 3.5.3. Les diagnostics ont été simplifiés à des types réellement exposés.

### Synchroniser automatiquement toutes les variables OAR
Explicitement rejeté lors de la généralisation v0.12 : certaines variables sont vanilla/STR-owned. Les auto-synchroniser pourrait créer double pilotage, jitter et trafic inutile.

## Corrections validées

- v0.7 : vrai input `OffsetGPMA` identifié et rejoué.
- v0.11.0 : synchronisation de `iGPMAAnimationType` / `iGPMAOffsetType` avant replay, sélection OAR distante correcte.
- v0.11.1 : suppression de l'injection NPC, reset GPMA propre.
- v0.11.4 : suppression du marqueur `AnimObjectHelmetInvisible` après stop, y compris recréation tardive ; le casque reliquat ne reste plus en main.
- v0.12.1 : build MSVC de la découverte OAR corrigé.

## Généralisation v0.12.x

Le moteur générique utilise des profils texte `.rule/.rules` :
- `event` : input de graphe à retransmettre ;
- `bool`, `int`, `float` : variable de graphe à synchroniser.

Les valeurs sont capturées avant les inputs du PlayerCharacter et seulement renvoyées lorsqu'elles changent.

Le transport utilise le même canal fiable + ordonné pour les variables et événements, afin que l'état arrive avant l'input correspondant.

La découverte OAR au démarrage recherche des chaînes `"graphVariable"` dans des `config.json` sous deux racines communes. Elle est diagnostique uniquement ; elle ne détermine pas le type de variable et n'active rien.

## État de validation à retenir

- Le chemin Helmet Toggle v0.11.4 a été validé visuellement à deux clients, y compris disparition du casque reliquat.
- Le build v0.12.1 a été confirmé réussi par l'utilisateur après le correctif MSVC.
- Aucune preuve de test runtime complet de la couche générique v0.12.1 n'est présente dans l'historique accessible au moment de cette restructuration.
- La v0.13.0 de restructuration documentaire ne modifie intentionnellement pas le comportement runtime de v0.12.1.

## Cible suivante connue

La demande explicite est de généraliser la prise en charge des animations custom. Smooth Moveset a été cité comme cible suivante probable.

Approche prévue :
1. lancer avec la découverte OAR active ;
2. récupérer les `OARVarCandidate` provenant de Smooth Moveset ;
3. distinguer variables custom et variables déjà pilotées par STR ;
4. inspecter l'archive/configuration du mod si les logs ne suffisent pas ;
5. créer `SmoothMoveset.rules` sans hardcode C++ si possible ;
6. comparer le comportement local/proxy et les `ClipSelection`.

Ne pas annoncer Smooth Moveset comme supporté tant que ce profil n'a pas été créé et validé à deux clients.

## Préférences de développement durables

- Les changements doivent être publiés sur le dépôt du projet.
- Travail habituel directement sur `main`.
- L'utilisateur compile localement avec `git pull` puis `.\build_release.bat`.
- Versioning : patch pour correctif ou petite feature ; minor pour restructuration conséquente.
- Tous les fichiers portant la version doivent rester cohérents.
- Les logs des deux clients sont la base des diagnostics multijoueur.
- Préférer une solution générique/configurable à un hardcode spécifique lorsqu'elle est sûre.
