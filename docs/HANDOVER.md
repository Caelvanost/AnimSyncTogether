# Passation

## À lire en premier

1. [../AGENTS.md](../AGENTS.md)
2. [STATUS.md](STATUS.md)
3. [MEMORY.md](MEMORY.md)
4. [ARCHITECTURE.md](ARCHITECTURE.md)
5. [KNOWN_ISSUES.md](KNOWN_ISSUES.md)

## Contexte essentiel

AnimSync Together complète Skyrim Together Reborn pour les animations custom. Le projet ne cherche pas à synchroniser toutes les animations : STR conserve la locomotion/comportement natif, AnimSync ne transporte que l'état custom explicitement profilé.

L'identité distante est exclusivement fournie par STRPluginMessagingAPI ProxyResolver.

Le principe validé avec Helmet Toggle est :
```text
état custom local
→ variables de graphe
→ événement custom
→ STRPM fiable/ordonné
→ proxy distant
→ application des variables
→ clear cache OAR
→ replay event
→ OAR choisit le même replacement
```

## État au 2026-12-06

- Version dépôt après restructuration : **0.13.0**.
- Runtime identique intentionnellement à **0.12.1** hors métadonnées de version.
- Branche : `main`.
- Helmet Toggle validé historiquement jusqu'à v0.11.4.
- Build v0.12.1 confirmé réussi.
- Couche générique v0.12+ pas encore prouvée par un test runtime complet dans les sources accessibles.
- Aucun profil Smooth Moveset n'existe encore.

## Dernier problème technique résolu

v0.12.1 : build MSVC cassé par un most vexing parse dans la lecture des `config.json` OAR. Corrigé par :
```cpp
const std::string content{
    std::istreambuf_iterator<char>{ input },
    std::istreambuf_iterator<char>{}
};
```

## Dernier problème runtime résolu

v0.11.4 : le casque restait parfois en main sur le proxy. Cause : `AnimObjectHelmetInvisible` recréé après `OffsetGPMAStop`. Le cleanup direct du node a été validé par les logs et visuellement.

Ne pas revenir à `NotifyAnimationGraph("AnimObjectUnequip")` : cette approche a déjà échoué.

## Travail demandé en cours

Généraliser la gestion des animations custom.

Cible suivante discutée : **Smooth Moveset**.

### Prochaine action concrète
1. vérifier localement `git status` ;
2. pull/build v0.13.0 ;
3. installer sur deux clients ;
4. retester Helmet Toggle ;
5. exécuter des transitions Smooth Moveset ;
6. fournir les deux `AnimSyncTogether.log` ;
7. extraire les `OARVarCandidate` Smooth ;
8. construire un profil explicite ;
9. tester avant d'annoncer le support.

## Précautions majeures

- pas de ProcessLists/proxy guessing ;
- pas de matching nom ;
- pas d'output rejoué comme input ;
- pas d'auto-sync de toutes les variables OAR ;
- callbacks réseau -> task SKSE avant RE ;
- pas de force-push ;
- synchroniser toutes les versions ;
- ne pas confondre animation et état d'affichage IED/DAV.

## Informations potentiellement manquantes

Cette passation ne contient pas :
- les modifications locales éventuellement présentes sur le PC utilisateur ;
- une mémoire Codex locale non accessible ;
- des fichiers non poussés ;
- un résultat runtime v0.12.1 générique, car aucun n'était disponible pendant la restructuration.

Vérifier ces points avant de conclure qu'ils n'existent pas.
