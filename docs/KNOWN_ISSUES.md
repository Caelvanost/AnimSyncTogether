# Problèmes connus

Les issues résolues importantes sont conservées pour éviter les régressions.

## Ouverts

### KI-001 — Couche générique v0.12+ insuffisamment validée en runtime

- **Gravité** : élevée pour une publication stable ; modérée pour Beta.
- **Symptôme** : inconnu ; absence de preuve runtime complète, pas un bug confirmé.
- **Reproduction** : déployer un profil générique et tester à deux clients.
- **Attendu** : variables reçues avant l'événement, replacement distant identique.
- **Observé** : compilation v0.12.1 confirmée ; résultat runtime générique non documenté.
- **Fichiers** : `GraphVariableSync.cpp`, `STRPMClient.cpp`, `SyncRules.cpp`.
- **Statut** : à valider.

### KI-002 — Payload d'événement transporté mais ignoré

- **Gravité** : modérée.
- **Symptôme** : un mod dont l'input dépend d'un payload ne peut pas être reproduit complètement.
- **Cause** : `ApplyAnimationMessage` fait `(void)payload`.
- **Contournement** : profils limités aux événements dont le tag suffit.
- **Statut** : limitation connue.

### KI-003 — Taille fixe des noms/tags

- **Gravité** : faible à modérée.
- **Détail** : `tag[64]`, `payload[128]`; `CopyField` tronque silencieusement.
- **Impact** : noms de variables/événements très longs peuvent devenir invalides ou ne plus matcher les règles.
- **Statut** : ouvert.

### KI-004 — Discovery OAR par recherche textuelle

- **Gravité** : faible.
- **Cause** : extraction de `"graphVariable"` sans parseur JSON.
- **Risques** : faux positifs, cas échappés/formatés atypiquement.
- **Contournement** : considérer `OARVarCandidate` comme diagnostic à vérifier manuellement.
- **Statut** : ouvert.

### KI-005 — Pas de hot reload des profils

- **Gravité** : faible.
- **Cause** : `SyncRules::Initialize()` est idempotent et ne recharge qu'une fois.
- **Contournement** : redémarrer le jeu après modification des règles.
- **Statut** : ouvert.

### KI-006 — OARClient ne retente pas un chargement après échec

- **Gravité** : faible dans le cycle normal, potentiellement modérée en ordre de chargement atypique.
- **Cause** : `attemptedLoad_`.
- **Attendu** : OAR est normalement chargé à `kDataLoaded`.
- **Statut** : ouvert.

### KI-007 — Proxy sans graph manager lors du mapping

- **Gravité** : faible à confirmer.
- **Symptôme possible** : `AttachActorByFormID` échoue et aucun retry spécifique n'est planifié si le mapping ne change plus.
- **Contournement** : reconnexion/mapping update dans les cas observés.
- **Statut** : risque théorique non reproduit récemment.

### KI-008 — Absence de tests automatisés et CI

- **Gravité** : modérée pour maintenabilité.
- **Statut** : ouvert.

### KI-009 — Incompatibilité de version protocole silencieuse

- **Gravité** : faible.
- **Symptôme** : deux versions différentes peuvent ignorer les paquets si taille/version ne correspond pas.
- **Contournement** : installer la même version sur tous les clients.
- **Statut** : comportement actuel.

## Résolus / historiques

### KI-H01 — Détection heuristique des proxies

- **Résolu** : v0.3.
- **Ancien comportement** : scan/candidats dynamiques.
- **Solution** : STRPM ProxyResolver.
- **Régression à éviter** : ne jamais réintroduire ProcessLists/FormID/name matching.

### KI-H02 — `AnimObjectUnequip` rejoué comme input

- **Résolu** : diagnostic v0.5/v0.6.
- **Observé** : `NotifyAnimationGraph` retourne `false`.
- **Solution** : capturer les vrais inputs PlayerCharacter.
- **Régression à éviter** : outputs = diagnostics seulement.

### KI-H03 — Helmet Toggle choisit le GPMA générique sur proxy

- **Résolu** : v0.11.0.
- **Cause** : `iGPMAAnimationType` absent sur le proxy.
- **Solution** : synchroniser état GPMA avant `OffsetGPMA`.

### KI-H04 — `HT_NPCSpellMonitor` concurrent

- **Résolu** : v0.11.1.
- **Solution** : suppression de l'injection.

### KI-H05 — Erreur de compilation constness v0.11.1

- **Résolu** : v0.11.2.
- **Erreur** : setter appelé sur acteur déduit const depuis `event->holder`.
- **Solution** : récupérer FormID puis `LookupByID<RE::Actor>` mutable.

### KI-H06 — Casque reliquat en main

- **Résolu** : v0.11.4.
- **Cause** : `AnimObjectHelmetInvisible` recréé après stop, surveillé par IED.
- **Solution** : cleanup direct du node après stop et draw tardif.
- **Validation** : utilisateur confirme disparition du reliquat.

### KI-H07 — Build MSVC discovery OAR

- **Résolu** : v0.12.1.
- **Erreur** : most vexing parse sur `std::string(istreambuf_iterator...)`.
- **Solution** : initialisation par accolades.
