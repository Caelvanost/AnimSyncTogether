# Changelog

Historique reconstitué à partir du dépôt Git et des échanges de développement disponibles. Les entrées ci-dessous ne prétendent pas décrire des versions pour lesquelles aucune trace fiable n'existe.

## [0.13.0] - 2026-12-06

### Documentation
- Mise en place de l'architecture documentaire persistante du projet.
- Ajout de `AGENTS.md`, `CHANGELOG.md` et des documents de reprise, mémoire, architecture, décisions, exigences, conventions et roadmap.
- Mise à niveau de la documentation du protocole et des tests, auparavant restée aux jalons v0.3/v0.9.
- Durcissement de `.gitignore` pour les fichiers locaux d'agents et secrets courants.

### Modifié
- Version du projet portée à 0.13.0 conformément à la règle de versioning du projet pour une restructuration conséquente.
- Aucun changement de comportement runtime intentionnel par rapport à v0.12.1.

## [0.12.1] - 2026-08-20

### Corrigé
- Correction du build MSVC dans la découverte des configs OAR : remplacement d'une construction ambiguë d'`istreambuf_iterator` par une initialisation par accolades.
- Commit principal : `499ba1db0586`.

## [0.12.0] - 2026-08-20

### Ajouté
- Moteur générique data-driven de profils `.rule/.rules`.
- Synchronisation de variables de graphe `bool`, `int` et `float`.
- Transport ordonné de deux types de messages : `GraphVariable` et `AnimationEvent`.
- Déduplication locale des valeurs de variables.
- Profil packagé `HelmetToggle2.rules`.
- Découverte diagnostique des `graphVariable` référencées dans les `config.json` OAR.
- Armement des diagnostics OAR pour tous les événements profilés.
- Commits structurants : `e48d45b0322d` à `ffdb44d63615`.

### Limitation connue
- La découverte OAR n'active aucune synchronisation automatiquement.

## [0.11.4] - 2026-08-20

### Corrigé
- Suppression du casque reliquat en main sur proxy STR en retirant directement le nœud `AnimObjectHelmetInvisible` du scene graph.
- Gestion des recréations tardives du marqueur après `OffsetGPMAStop`.
- Commits : `cdf14fda761c`, `29a2145e9500`.

### Validé
- Test deux clients : animation correcte et disparition du casque reliquat.

## Note historique — build de test 0.11.3

Un build de test 0.11.3 a été utilisé pendant le diagnostic, mais aucune release 0.11.3 n'apparaît dans l'historique `main`. Il tentait de rejouer `AnimObjectUnequip` via `NotifyAnimationGraph`; les logs ont confirmé `result=false`. Cette approche est abandonnée.

## [0.11.2] - 2026-08-20

### Corrigé
- Correction de constness CommonLib dans le reset GPMA des outputs proxy : résolution d'un `RE::Actor*` mutable par FormID.
- Commit : `2ba5b5517e86`.

## [0.11.1] - 2026-08-20

### Modifié
- Suppression de l'injection temporaire `HT_NPCSpellMonitor`.
- Reset local de `iGPMAAnimationType` lors d'un output proxy `OffsetGPMAStop`.
- Commits : `d70be32da2ad`, `907f2e5e1cd9`, `3fcae56be136`.

## [0.11.0] - 2026-08-20

### Ajouté
- Synchronisation de `iGPMAAnimationType` et `iGPMAOffsetType`.
- Application des variables sur le proxy avant `OffsetGPMA`.
- Maintien de l'ordre Helmet Toggle : stop puis reset.
- Commits : `7fce21421dd5`, `5ded8359bb48`, `0f2d34bc68e0`.

### Validé
- OAR sélectionne sur le proxy les mêmes clips Helmet Toggle que localement.

## [0.10.0] - 2026-08-20

### Ajouté
- Client API OAR Animations v1.
- Lecture des informations de remplacement OAR.
- Invalidation du cache de conditions OAR avant replay GPMA.
- Commits : `1a19e495cbe6`, `221659b83a99`, `da849e573822`, `621f94392774`.

## [0.9.2] - 2026-08-20

### Corrigé
- Adaptation des diagnostics de clip à CommonLibSSE-NG flatrim 3.5.3 sans headers Havok indisponibles.
- Commits : `62600c1ecb38`, `4dd6c24bde93`.

## [0.9.0] - 2026-08-20

### Ajouté
- Probe `hkbClipGenerator::Activate` et diagnostics de sélection de clip/OAR.
- Commits : `a61b598bdfd1` à `616fc215f550`.

## [0.8.0] - 2026-08-20

### Expérimental
- Injection de `HT_NPCSpellMonitor` sur proxies STR pour tester le chemin NPC de Helmet Toggle.
- Approche ensuite abandonnée car insuffisante et susceptible d'introduire un stop concurrent.
- Commits : `1940554be3fd`, `a14035994d16`.

## [0.7.0] - 2026-08-20

### Ajouté
- Replay des vrais inputs `OffsetGPMA` / `OffsetGPMAStop` validés par le hook PlayerCharacter.
- Arrêt de la retransmission des outputs de graphe.
- Commits : `1ccb7e94fbb8`, `bb8a8e982586`, `1ee8dca087cd`.

## [0.6.0] - 2026-08-19

### Ajouté
- Hook de `PlayerCharacter::NotifyAnimationGraph`.
- Diagnostic des vrais inputs d'animation.
- Désactivation du replay erroné de la v0.5.
- Commits : `6a1e6456cbac` à `f6d1f77118b4`.

## [0.5.0] - 2026-08-19

### Expérimental
- Première tentative de replay du trigger casque sur proxy.
- Cette tentative a permis d'établir que `AnimObjectUnequip` est un output, pas un input rejouable.
- Commits : `f0194cf8b7b3`, `1ae168b20ccf`.

## [0.4.0] - 2026-08-19

### Ajouté
- Probe de transport d'événements casque via STRPM.
- Commits : `a56ddb4e42a4`, `068e5a22a100`, `0d369146950c`.

## [0.3.0] - 2026-08-19

### Ajouté
- Intégration de STRPM ProxyResolver et du cycle de vie des mappings.
- Attache/détache des probes sur proxies résolus.
- Commits : `e8117b326d55` à `3dd82f6a7a2d`.

## [0.2.0] - 2026-08-18

### Expérimental
- Détection heuristique de proxies dynamiques STR.
- Approche supprimée dès que la responsabilité d'identité a été confiée à STRPM.
- Commits : `7b72db3b62b1`, `ee19a5d5d920`, `96a92b38b7b4`.

## [0.1.1] - 2026-08-18

### Corrigé
- Ordre d'initialisation SKSE/logging.
- Retry de l'attachement du probe lorsque le graphe joueur devient disponible.
- Corrections de build CommonLib/PCH.

## [0.1.0] - 2026-08-18

### Ajouté
- Bootstrap SKSE/CommonLibSSE-NG.
- Probe local d'événements de graphe.
- Infrastructure initiale de diagnostic proxy.
- Build CMake/vcpkg, packaging Vortex, licence MIT et documentation initiale.
