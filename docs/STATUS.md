# État actuel

Dernière mise à jour documentaire : **2026-12-06**.

## Version

- Version après restructuration : **0.13.0**
- Version runtime de référence avant restructuration : **0.12.1**
- Branche distante auditée : **main**
- HEAD pré-restructuration : `a432ec340f27eea0411e0a7c9eb048ad035c9d31`
- La v0.13.0 est une restructuration documentaire/du dépôt ; aucun changement runtime intentionnel n'est introduit par rapport à v0.12.1.

## État Git

Le dépôt GitHub distant a été audité.

**Non vérifiable depuis l'environnement de restructuration** :
- `git status` sur le poste utilisateur ;
- modifications locales non poussées ;
- stash local ;
- fichiers non suivis locaux ;
- mémoire locale Codex.

Avant tout `git pull`, vérifier ces éléments localement si le poste contient des travaux en cours.

## Fonctionnalités opérationnelles dans le code

- Plugin SKSE/CommonLibSSE-NG.
- Hook des inputs du PlayerCharacter.
- Sink d'outputs du joueur/proxies.
- ProxyResolver STRPM et cycle add/update/remove/clear.
- Canal STRPM fiable + ordonné.
- Protocole interne v3.
- Profils `.rule/.rules`.
- Synchronisation de variables bool/int/float avec déduplication.
- Replay d'événements explicitement profilés.
- Invalidation du cache OAR.
- Diagnostics `ClipSelection`.
- Découverte diagnostique de `graphVariable` OAR.
- Profil Helmet Toggle 2.
- Cleanup `AnimObjectHelmetInvisible`.

## Validation connue

### Confirmé
- **v0.12.1** : compilation Release confirmée par l'utilisateur après correction MSVC.
- **v0.11.4** : test deux clients, animation Helmet Toggle correcte et aucun casque reliquat en main.
- **v0.11.0** : le proxy sélectionne les bons replacements OAR Helmet Equip/Unequip et Hood Equip/Unequip lors des tests rapportés.

### Non confirmé
- Test runtime complet de la couche générique de profils/variables v0.12.1.
- Non-régression Helmet Toggle spécifiquement sous v0.12.1/v0.13.0.
- Support Smooth Moveset.
- Compatibilité de profils additionnels.

## Travaux en cours

Objectif actif : généralisation aux animations custom, avec Smooth Moveset comme prochaine cible discutée.

Aucun `SmoothMoveset.rules` n'existe dans le dépôt à la date de cette mise à jour.

## Blocages actuels

Aucun blocage de compilation connu après v0.12.1.

Le prochain besoin est de données runtime :
- logs des deux clients ;
- `OARVarCandidate` de Smooth Moveset ;
- éventuellement archive/configuration du mod si les logs ne suffisent pas.

## Dette technique prioritaire

- pas de tests automatisés ;
- pas de CI ;
- parser OAR discovery textuel ;
- payload des événements non appliqué ;
- champs protocole à taille fixe/troncature silencieuse ;
- pas de hot reload des profils ;
- `OARClient::attemptedLoad_` n'autorise pas de retry après un premier échec ;
- attachement d'un proxy sans graph manager n'a pas de mécanisme de retry dédié.

Voir [KNOWN_ISSUES.md](KNOWN_ISSUES.md).

## Prochaines actions recommandées

1. Vérifier `git status` local avant pull.
2. `git pull`.
3. Compiler 0.13.0 avec `.\build_release.bat`.
4. Installer la même version sur les deux clients.
5. Faire un test de non-régression Helmet Toggle.
6. Produire des mouvements/transitions Smooth Moveset.
7. Collecter les deux logs.
8. Construire le profil Smooth Moveset à partir des candidats réellement observés.
