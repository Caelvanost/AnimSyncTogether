# Index de la documentation

Ce dossier est la source documentaire persistante d'AnimSync Together. Un nouvel agent doit commencer par [../AGENTS.md](../AGENTS.md), puis [STATUS.md](STATUS.md) et [HANDOVER.md](HANDOVER.md).

| Fichier | Rôle | À consulter quand |
|---|---|---|
| [MEMORY.md](MEMORY.md) | Mémoire durable du projet, enseignements et contexte implicite | Reprise après interruption, compréhension des pièges historiques |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Architecture technique, composants, flux et points d'extension | Avant toute modification de code ou de protocole |
| [DECISIONS.md](DECISIONS.md) | Registre des décisions techniques/produit | Avant de remettre en cause une approche existante |
| [ROADMAP.md](ROADMAP.md) | Priorités, travaux demandés et suggestions | Planification |
| [STATUS.md](STATUS.md) | État instantané de la branche et des validations | Début et fin de session |
| [KNOWN_ISSUES.md](KNOWN_ISSUES.md) | Problèmes ouverts et incidents résolus utiles | Debug, non-régression |
| [REQUIREMENTS.md](REQUIREMENTS.md) | Exigences fonctionnelles et techniques traçables | Conception et critères d'acceptation |
| [CONVENTIONS.md](CONVENTIONS.md) | Style, versioning, Git, logging, règles de maintenance | Avant de coder ou publier |
| [DEVELOPMENT.md](DEVELOPMENT.md) | Environnement, build, debug, packaging | Mise en place d'un poste de développement |
| [TESTING.md](TESTING.md) | Stratégie et scénarios de validation | Avant merge/publication ou après un correctif |
| [HANDOVER.md](HANDOVER.md) | Passation rapide sans mémoire préalable | Reprise immédiate par un nouvel agent |
| [PROTOCOL.md](PROTOCOL.md) | Détails du protocole STRPM et évolution historique | Modification du transport ou du mapping |

À la racine :
- [../README.md](../README.md) : documentation publique générale ;
- [../CHANGELOG.md](../CHANGELOG.md) : historique des versions ;
- [../AGENTS.md](../AGENTS.md) : règles obligatoires pour agents.

## Sources de vérité

- **Code source** : comportement actuellement implémenté.
- **REQUIREMENTS.md** : comportement attendu.
- **STATUS.md** : niveau de validation actuel.
- **DECISIONS.md** : raison des choix.
- **MEMORY.md** : connaissances historiques ou implicites non évidentes dans le code.

Toute divergence doit être signalée, pas masquée.
