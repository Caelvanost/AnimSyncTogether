# AGENTS.md — AnimSync Together

Ce fichier est le point d'entrée obligatoire pour tout agent ou développeur intervenant sur le dépôt.

## Projet

AnimSync Together est un plugin SKSE/CommonLibSSE-NG pour Skyrim Together Reborn (STR). Il synchronise sélectivement l'état d'animation custom manquant sur les proxies distants : variables de graphe, événements d'entrée explicitement autorisés et état OAR associé.

Le projet ne remplace pas la synchronisation native de STR et ne doit pas prendre possession de la locomotion ou des transitions déjà gérées par STR.

## À lire avant toute modification

1. Lire ce fichier.
2. Lire [docs/STATUS.md](docs/STATUS.md).
3. Lire [docs/HANDOVER.md](docs/HANDOVER.md).
4. Consulter [docs/INDEX.md](docs/INDEX.md).
5. Lire les documents pertinents pour la tâche.
6. Vérifier l'état Git local et les modifications non commitées.
7. Examiner les décisions et problèmes connus avant de modifier le code.

Si l'état Git local n'est pas accessible depuis l'environnement de l'agent, le signaler explicitement et ne pas prétendre l'avoir vérifié.

## Contraintes impératives

- Préserver les modifications locales existantes.
- Ne pas réécrire l'historique Git et ne jamais faire de push forcé.
- Ne pas supprimer, déplacer ou renommer un fichier source sans justification technique claire.
- Ne jamais scanner `RE::ProcessLists`, deviner un FormID dynamique ou identifier un proxy STR par nom d'acteur. L'identité distante appartient à STRPM ProxyResolver.
- Les FormID de proxies sont locaux au client et ne sont jamais des identifiants réseau globaux.
- Tout callback STRPM susceptible d'être hors game thread doit copier ses données puis planifier l'accès/mutation Skyrim via `SKSE::TaskInterface`.
- Ne jamais rejouer un output de graphe comme s'il s'agissait d'un input. Exemple historique : `AnimObjectUnequip` retourne `false` via `NotifyAnimationGraph`.
- Ne pas synchroniser automatiquement toutes les variables OAR. Seules les règles explicites `.rules` sont autorisées.
- Ne pas doubler les animations natives STR. Les événements custom doivent être explicitement profilés.
- AnimSync possède la synchronisation d'animation, pas l'état général d'équipement IED/DAV. Les exceptions de compatibilité doivent être minimales et documentées.
- Ne stocker aucun secret, jeton, mot de passe, cookie, fichier d'authentification ChatGPT/Codex ou donnée personnelle inutile dans le dépôt.

## Versioning et publication

Consigne permanente du projet :

- correctif de bug ou ajout de feature mineur : incrémenter le dernier nombre ;
- changement structurel conséquent : incrémenter le deuxième nombre et remettre le patch à zéro ;
- synchroniser systématiquement la version dans `include/AnimSyncTogether/Version.h`, `CMakeLists.txt`, `vcpkg.json`, `build_release.bat`, README/CHANGELOG et noms d'archives ;
- publier les changements du projet sur son dépôt correspondant ;
- la branche de travail habituelle est `main` ;
- cette consigne permanente autorise le commit/push normal sans demander une autorisation séparée, mais n'autorise jamais un force-push.

## Build connu

Environnement de référence actuellement connu : Windows, Visual Studio 18 (2026), MSVC 14.51.36231, Windows SDK 10.0.26100, vcpkg, CommonLibSSE-NG flatrim 3.5.3.

Commandes utilisateur habituelles :

```powershell
git pull
.\build_release.bat
```

Le build produit `dist/AnimSyncTogether-vX.Y.Z.zip`.

Voir [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) pour le détail.

## Validation

Il n'existe actuellement ni suite de tests automatisés ni CI connue. Ne jamais présenter un test non exécuté comme réussi.

Avant une publication runtime, privilégier :
- compilation Release ;
- test à deux clients STR ;
- logs `AnimSyncTogether.log` des deux clients ;
- comparaison local/proxy des marqueurs `GraphVarTx/Rx`, `AnimTx/Rx`, `ClipSelection` et diagnostics spécifiques.

Voir [docs/TESTING.md](docs/TESTING.md).

## Documentation persistante

La documentation est une partie du produit. Toute évolution du comportement doit mettre à jour les documents concernés.

Documents principaux :
- [docs/MEMORY.md](docs/MEMORY.md) : connaissances durables non évidentes dans le code ;
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) : architecture et flux ;
- [docs/DECISIONS.md](docs/DECISIONS.md) : décisions historiques ;
- [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) : comportement attendu ;
- [docs/KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md) : problèmes connus et résolus utiles ;
- [docs/ROADMAP.md](docs/ROADMAP.md) : priorités ;
- [docs/STATUS.md](docs/STATUS.md) : état instantané ;
- [docs/HANDOVER.md](docs/HANDOVER.md) : reprise immédiate.

## Fin de session

Avant de considérer une tâche comme terminée :

1. Examiner le diff.
2. Exécuter les vérifications pertinentes possibles.
3. Mettre à jour `docs/STATUS.md`.
4. Mettre à jour `docs/HANDOVER.md`.
5. Mettre à jour `docs/MEMORY.md` si une connaissance durable a été acquise.
6. Mettre à jour `docs/DECISIONS.md` si une décision importante a été prise.
7. Mettre à jour `docs/KNOWN_ISSUES.md` si un problème a été identifié/résolu.
8. Mettre à jour `docs/ROADMAP.md` si les priorités changent.
9. Mettre à jour spécifications et architecture si nécessaire.
10. Mettre à jour `CHANGELOG.md` lorsque pertinent.
11. Fournir un bilan des modifications et des tests réellement effectués.
