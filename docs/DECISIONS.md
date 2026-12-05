# Registre des décisions

Format inspiré des ADR. Les dates proviennent de l'historique Git lorsqu'elles sont connues. Les justifications non prouvées sont indiquées comme telles.

## ADR-001 — STRPM possède l'identité des joueurs distants

- **Date** : 2026-08-18 / 2026-08-19
- **Statut** : acceptée
- **Contexte** : les premières versions ont expérimenté une détection heuristique des proxies STR.
- **Problème** : les FormID sont locaux au client et les heuristiques de ProcessLists/plages dynamiques/noms ne constituent pas une identité réseau fiable.
- **Décision** : utiliser exclusivement STRPluginMessagingAPI ProxyResolver pour `ConnectionID <-> FormID local`.
- **Justification** : évite la duplication de responsabilité avec STRPM et les faux positifs.
- **Alternatives** : scan `RE::ProcessLists`, plage de FormID, nom d'acteur.
- **Conséquences** : AnimSync dépend de STRPM pour les mappings ; aucun FormID n'est transmis comme identité globale.
- **Références** : commits `5f54e43a341f`, `28426490a957`, `aeb4675a17fe`, `bec0fb7d0f39` ; `src/STRPMClient.cpp`.

## ADR-002 — Les callbacks réseau ne mutent pas Skyrim hors game thread

- **Date** : 2026-08-19
- **Statut** : acceptée
- **Contexte** : callbacks de mappings/messaging STRPM potentiellement asynchrones.
- **Décision** : copier les données puis utiliser `SKSE::TaskInterface` avant tout lookup/mutation RE.
- **Conséquences** : chemins `QueueMappingEvent`, `QueueAnimationMessage`, `QueueGraphVariableMessage`.
- **Références** : `src/STRPMClient.cpp`.

## ADR-003 — Synchroniser les vrais inputs, jamais les outputs de graphe

- **Date** : 2026-08-19 / 2026-08-20
- **Statut** : acceptée
- **Contexte** : v0.5 a tenté de rejouer `AnimObjectUnequip`.
- **Problème** : `NotifyAnimationGraph("AnimObjectUnequip")` retourne `false`.
- **Décision** : hooker `PlayerCharacter::NotifyAnimationGraph` pour identifier les inputs réellement acceptés ; garder les outputs comme diagnostics.
- **Alternatives** : retransmettre les outputs observés.
- **Conséquences** : `OffsetGPMA` / `OffsetGPMAStop` sont transmis ; les outputs `AnimObj*` ne le sont pas.
- **Références** : commits `1ae168b20ccf`, `6a1e6456cbac`, `bb8a8e982586`.

## ADR-004 — Reproduire l'état qui sélectionne l'animation, pas transmettre les HKX

- **Date** : 2026-08-20
- **Statut** : acceptée
- **Contexte** : le proxy exécutait `OffsetGPMA` mais OAR choisissait un clip différent.
- **Décision** : synchroniser les variables de graphe nécessaires avant l'input puis laisser OAR choisir localement son replacement.
- **Justification** : messages réseau compacts, pas de streaming d'assets, cohérence avec OAR.
- **Références** : v0.11.0, commits `7fce21421dd5`, `5ded8359bb48`, `0f2d34bc68e0`.

## ADR-005 — Pour Helmet Toggle, synchroniser `iGPMAAnimationType` et `iGPMAOffsetType`

- **Date** : 2026-08-20
- **Statut** : acceptée
- **Contexte** : inspection de Helmet Toggle 2 v3.6.1.
- **Décision** : appliquer ces variables avant `OffsetGPMA` ; conserver l'ordre stop puis reset.
- **Alternative rejetée** : considérer le proxy non-PlayerCharacter comme incompatible avec les conditions OAR.
- **Conséquences** : clips Helmet Equip/Unequip/Hood correctement sélectionnés sur proxy.
- **Références** : `config/Rules/HelmetToggle2.rules`, `src/AnimationInputProbe.cpp`, `src/STRPMClient.cpp`.

## ADR-006 — Abandon de l'injection `HT_NPCSpellMonitor`

- **Date** : 2026-08-20
- **Statut** : abandonnée
- **Contexte** : v0.8 a injecté le spell NPC de Helmet Toggle pour tester son chemin proxy.
- **Problème** : le spell ne réplique pas l'état du joueur distant et peut exécuter une logique concurrente, notamment un stop précoce.
- **Décision** : retirer complètement l'injection en v0.11.1.
- **Références** : commits `1940554be3fd`, `a14035994d16`, puis `d70be32da2ad`, `907f2e5e1cd9`.

## ADR-007 — Nettoyer le node Helmet Toggle plutôt que rejouer `AnimObjectUnequip`

- **Date** : 2026-08-20
- **Statut** : acceptée
- **Contexte** : un build de test 0.11.3 laissait un casque résiduel en main.
- **Problème** : le node `AnimObjectHelmetInvisible` pouvait être recréé après `OffsetGPMAStop`; rejouer `AnimObjectUnequip` échouait.
- **Décision** : détacher directement les copies stale du node sur le scene graph du proxy, sur tâche SKSE, y compris après draw tardif.
- **Conséquences** : correctif validé en v0.11.4.
- **Références** : commits `cdf14fda761c`, `29a2145e9500`; `src/AnimationProbe.cpp`.

## ADR-008 — Généralisation data-driven par profils explicites

- **Date** : 2026-08-20
- **Statut** : acceptée
- **Contexte** : besoin de prendre en charge d'autres mods, notamment des movesets OAR.
- **Décision** : profils `.rule/.rules` déclarant événements et variables `bool/int/float`.
- **Justification** : ajouter une compatibilité sans recompiler le DLL.
- **Références** : commits `e48d45b0322d` à `1bfbd5575e7b`; `src/SyncRules.cpp`.

## ADR-009 — Ne jamais auto-synchroniser toutes les variables OAR découvertes

- **Date** : 2026-08-20
- **Statut** : acceptée
- **Contexte** : v0.12 ajoute une découverte des `graphVariable`.
- **Problème** : OAR peut référencer des variables vanilla déjà pilotées par STR.
- **Décision** : discovery = diagnostic seulement ; activation uniquement via règles explicites.
- **Conséquences** : création manuelle/analysée des profils de compatibilité.
- **Références** : `src/SyncRules.cpp`, commits `434c26a7b3be`, `0afe0b48bd89`.

## ADR-010 — Variables et événements partagent le même canal fiable + ordonné

- **Date** : 2026-08-20
- **Statut** : acceptée
- **Décision** : utiliser `caelvanost.animsynctogether.anim.v1` avec `kMessageReliable | kMessageOrdered` pour `GraphVariable` et `AnimationEvent`.
- **Justification** : garantir que l'état profilé envoyé avant l'événement soit reçu dans cet ordre.
- **Références** : `src/STRPMClient.cpp`, protocole paquet v3.

## ADR-011 — Compatibilité Helmet Toggle conservée pendant la transition générique

- **Date** : 2026-08-20
- **Statut** : acceptée, temporaire
- **Contexte** : moteur générique v0.12 nouvellement introduit.
- **Décision** : conserver l'état GPMA historique embarqué dans les paquets événement en parallèle du nouveau transport de variables.
- **Conséquence** : redondance volontaire ; à retirer uniquement après validation suffisante du moteur générique.
- **Références** : `src/AnimationInputProbe.cpp`, `src/STRPMClient.cpp`.

## ADR-012 — Documentation persistante dans le dépôt

- **Date** : 2026-12-06
- **Statut** : acceptée
- **Contexte** : le projet doit être repris sans dépendre de la mémoire ChatGPT/Codex.
- **Décision** : `AGENTS.md` + documentation structurée sous `docs/`, mise à jour obligatoire à chaque changement pertinent.
- **Conséquences** : la fin de session inclut maintenance de STATUS/HANDOVER/MEMORY/DECISIONS/KNOWN_ISSUES/ROADMAP/CHANGELOG.
- **Références** : `AGENTS.md`, `docs/INDEX.md`.

## ADR-013 — Versioning du projet

- **Date** : consigne permanente antérieure à 2026-12-06
- **Statut** : acceptée
- **Décision** :
  - patch : bugfix ou feature mineure ;
  - minor : changement structurel conséquent ;
  - synchroniser toutes les occurrences de version.
- **Conséquence** : la restructuration documentaire porte la version à 0.13.0 sans modification runtime intentionnelle.
- **Références** : `AGENTS.md`, `docs/CONVENTIONS.md`.
