# Exigences

## Conventions

- **FR** : exigence fonctionnelle.
- **TR** : exigence technique.
- **NFR** : exigence non fonctionnelle.
- **AC** : critère d'acceptation.

## Fonctionnelles

### FR-001 — Synchroniser l'état custom manquant
AnimSync doit permettre de reproduire sur les proxies STR les animations custom qui dépendent d'un état non synchronisé nativement par STR.

### FR-002 — Ne pas doubler le comportement natif STR
Les animations déjà correctement reproduites par STR ne doivent pas être retransmises globalement par AnimSync.

### FR-003 — Compatibilité data-driven
Une compatibilité standard doit pouvoir être ajoutée via `.rule/.rules` sans recompilation du DLL si elle ne nécessite que :
- événements de graphe ;
- variables bool/int/float.

### FR-004 — Événements explicitement autorisés
Seuls les inputs déclarés par profil sont envoyés/rejoués.

### FR-005 — Variables explicitement autorisées
Seules les variables déclarées par profil sont synchronisées.

### FR-006 — Helmet Toggle 2
Le profil Helmet Toggle doit synchroniser `OffsetGPMA`, `OffsetGPMAStop`, `iGPMAAnimationType`, `iGPMAOffsetType`.

### FR-007 — Nettoyage du marqueur Helmet Toggle
Un proxy arrêté ne doit pas conserver un `AnimObjectHelmetInvisible` stale entraînant un casque visuel permanent en main.

### FR-008 — Diagnostics OAR
Le plugin doit permettre d'observer le replacement OAR sélectionné pendant une fenêtre diagnostique et de lier le résultat au local/proxy.

### FR-009 — Discovery OAR non destructive
La découverte des variables OAR doit rester diagnostique et ne doit pas auto-activer leur synchronisation.

## Techniques

### TR-001 — Identité réseau via STRPM
L'identité du sender est `ConnectionID`; le proxy local est résolu via ProxyResolver. Aucun FormID ne doit être traité comme identifiant global.

### TR-002 — Game thread
Tout accès/mutation RE provenant d'un callback STRPM potentiellement hors thread doit être exécuté via `SKSE::TaskInterface`.

### TR-003 — Ordre des messages
Les variables et événements d'un même flux doivent utiliser un transport fiable + ordonné afin que l'état puisse précéder l'input.

### TR-004 — Validation locale des règles
Le récepteur doit refuser un événement ou une variable non déclaré(e) dans ses règles locales.

### TR-005 — Déduplication
Une variable profilée inchangée ne doit pas être renvoyée inutilement.

### TR-006 — OAR
Après application d'une variable pertinente et avant replay d'un événement profilé, le cache OAR doit être invalidé si l'API est disponible.

### TR-007 — Outputs non retransmis
Les `BSAnimationGraphEvent` observés via sink sont des diagnostics/compatibilité locale et ne doivent pas être renvoyés au réseau.

### TR-008 — Version protocole
Les paquets doivent porter une version et les paquets incompatibles doivent être rejetés.

### TR-009 — Version de projet cohérente
Les fichiers de version/build/package/documentation doivent annoncer la même version.

## Non fonctionnelles

### NFR-001 — Maintenabilité
Favoriser profils configurables et composants à responsabilité claire plutôt que hardcodes mod-spécifiques.

### NFR-002 — Trafic limité
Ne pas envoyer toutes les variables OAR ni la locomotion vanilla ; dédupliquer les valeurs.

### NFR-003 — Diagnostic
Les logs doivent permettre de corréler émission, réception, actor proxy, application et sélection de clip.

### NFR-004 — Compatibilité
Environnement de validation actuel : Skyrim 1.6.1170 + STR + SKSE + CommonLibSSE-NG flatrim.

### NFR-005 — Documentation autonome
Le dépôt doit contenir suffisamment de contexte pour qu'un nouvel agent reprenne le projet sans historique ChatGPT/Codex.

## Comportements explicitement refusés

- scan de ProcessLists pour découvrir des proxies ;
- matching par nom ;
- heuristique de FormID ;
- transmission de HKX ;
- auto-sync global des variables OAR ;
- replay aveugle des outputs de graphe ;
- force-push/historique Git réécrit ;
- secrets dans le dépôt.

## Critères d'acceptation principaux

### AC-001 — Build
`build_release.bat` termine sans erreur et produit l'archive versionnée attendue.

### AC-002 — Transport générique
Pour une variable profilée modifiée :
- émetteur : `GraphVarTx` ;
- récepteur : `GraphVarRx ... applied=true`.

### AC-003 — Event profilé
Pour un input profilé accepté localement :
- `AnimInput ... result=true tracked=true` ;
- `AnimTxInput` ;
- distant `AnimRxInput ... replay=true result=true`.

### AC-004 — Helmet Toggle
Equip/unequip casque et capuche se jouent correctement sur les deux clients ; aucun casque reliquat n'est visible en main.

### AC-005 — Nouvelle compatibilité
Un mod n'est déclaré supporté qu'après test dans les deux directions sur deux clients avec logs correspondants.
