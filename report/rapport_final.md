# Rapport final — Fusion multimodale

TP d'interaction multimodale — UPSSITECH

## 1. Introduction

Une interface multimodale combine des indications produites par plusieurs canaux afin de reconstituer une intention. Une phrase comme « crée un cercle ici » décrit l'action et l'objet, mais laisse la position au pointage. Le problème est d'associer les bons événements malgré leur ordre d'arrivée, les délais de reconnaissance et les informations éventuellement contradictoires. Le paradigme *Put That There* illustre cette complémentarité entre parole et désignation.

Le système réalisé crée et déplace des formes dans une palette graphique à partir de la parole SRA5, des gestes OneDollarIvy et des clics. Il combine aussi une référence de couleur et une position. L'objectif est une commande cohérente issue d'au moins deux modalités, sans interpréter une entrée isolée comme une opération complète.

## 2. Architecture générale

```mermaid
flowchart LR
 S[SRA5 parole] --> I[Bus Ivy]
 G[OneDollarIvy geste] --> I
 P[Palette Processing clics] --> I
 I --> A[Adaptateur Python et file]
 A --> B[FusionBuffer]
 B --> D[DialogueController]
 D --> A
 A -->|Create Move GetColor| I
 I --> P
 P -->|ColorAt| I
```

SRA5 et OneDollarIvy assurent l'acquisition et la reconnaissance ; la palette fournit le pointage et exécute les opérations graphiques. Ivy transporte des messages textuels entre processus découplés. L'adaptateur Python analyse les messages et place les entrées dans une file ; une boucle unique les transmet au contrôleur. Ce dernier fusionne le contexte et produit une commande abstraite. L'adaptateur l'encode ensuite pour la palette. Une requête de couleur suit le trajet inverse et sa réponse est corrélée par identifiant.

## 3. Modélisation logicielle

```mermaid
classDiagram
 class InputEvent {
  +modality: Modality
  +kind: EventKind
  +payload: dict
  +received_at: float
  +confidence: float | None
 }
 class PaletteCommand {
  +action: str
  +shape: Shape
  +x: int
  +y: int
  +color: Color | None
  +from_x: int | None
  +from_y: int | None
 }
 class FusionBuffer {
  +window_s: float
  +add(event)
  +expire(now)
  +get_events(now)
  +clear()
 }
 class DialogueController {
  +state: DialogueState
  +started_at: float | None
  +default_position: tuple
  +pending_color_request: ColorLookupRequest | None
  +on_event(event)
  +on_tick(now)
  +on_color_result(request_id, color, now)
  +reset()
 }
 class ColorLookupRequest {
  +request_id: int
  +x: int
  +y: int
 }
 DialogueController *-- FusionBuffer
 FusionBuffer o-- InputEvent
 DialogueController --> PaletteCommand : produit
 DialogueController --> ColorLookupRequest : prépare
```

Les dataclasses d'événement et de commande séparent les représentations internes des chaînes Ivy. `FusionBuffer` conserve une file d'événements récents ; `DialogueController` dérive les valeurs sémantiques du contenu du buffer. `ColorLookupRequest` représente la requête en attente, sans dépendance Ivy dans le contrôleur. Les formes et couleurs internes sont exprimées en anglais, puis traduites pour la palette.

## 4. Automate de dialogue

```mermaid
stateDiagram-v2
 [*] --> IDLE
 IDLE --> COLLECTING: première entrée
 COLLECTING --> COLLECTING: informations incomplètes
 COLLECTING --> COLOR_LOOKUP: référence couleur et clics prêts
 COLLECTING --> IDLE: commande valide ou conflit ou expiration
 COLOR_LOOKUP --> COLOR_LOOKUP: entrée ou identifiant étranger ignoré
 COLOR_LOOKUP --> IDLE: réponse correspondante ou expiration
```

`IDLE` ne possède aucun contexte ; `COLLECTING` accumule les événements cohérents ; `COLOR_LOOKUP` attend une réponse de la palette. La création exige une action et une forme cohérentes et deux modalités contributives. « Ici » exige un clic. Le déplacement exige une forme ou une référence à la cible, et deux clics source puis destination. Une contradiction entre actions, formes ou couleurs parlées annule le contexte. Après une commande, un rejet ou une expiration, le contexte est vidé. Les détails et conditions figurent dans [fsm.md](../docs/fsm.md).

## 5. Matrice états / événements

| Événement | IDLE | COLLECTING | COLOR_LOOKUP |
| --- | --- | --- | --- |
| Entrée utilisateur avant échéance | Stocke et évalue ; démarre le dialogue | Stocke, contrôle et reste en attente, produit une commande, rejette ou prépare la recherche | Ignore |
| Entrée après échéance | Démarre un dialogue | Efface l'ancien contexte puis traite l'entrée comme nouvelle | Efface l'ancien contexte puis traite l'entrée comme nouvelle |
| Tick avant échéance | Sans effet | Sans effet | Sans effet |
| Tick après échéance | Sans effet | Réinitialise | Réinitialise |
| Réponse couleur sans requête | Ignore | Ignore | Sans objet |
| Réponse couleur, mauvais identifiant | Ignore | Ignore | Ignore si encore dans les délais |
| Réponse correspondante valide | Ignore | Ignore | Produit la création et réinitialise si dans les délais |
| Réponse correspondante invalide | Ignore | Ignore | Rejette et réinitialise si dans les délais |
| Réponse après échéance | Ignore | Ignore | Réinitialise sans commande |

Une réponse valide doit porter une couleur reconnue et correspondre à un contexte de création valide. La requête est préparée seulement pour une création avec référence couleur, sans couleur nommée ni référence de cible, avec une forme et le nombre exact de clics requis.

## 6. Fusion temporelle et chronogrammes

La durée est comptée depuis le premier événement, et non depuis le dernier. L'adaptateur instancie le contrôleur avec 8 s, alors que les constructeurs du contrôleur et du buffer ont un défaut de 4 s. La réponse couleur doit également arriver dans cette fenêtre. L'expiration intervient strictement au-delà de la durée. Les coordonnées suivantes sont illustratives.

### Voix puis pointage

```mermaid
sequenceDiagram
 participant S as SRA5
 participant M as Moteur
 participant P as Palette
 S->>M: create circle position_ref
 M->>M: conserver
 P->>M: Click 200 180
 M->>P: Create cercle 200 180
```

### Pointage puis voix

```mermaid
sequenceDiagram
 participant P as Palette
 participant M as Moteur
 participant S as SRA5
 P->>M: Click 200 180
 S->>M: create circle position_ref
 M->>P: Create cercle 200 180
```

### Voix et geste

```mermaid
sequenceDiagram
 participant S as SRA5
 participant M as Moteur
 participant G as OneDollarIvy
 participant P as Palette
 S->>M: create
 G->>M: Template Cercle
 M->>P: Create cercle 400 300
```

### Déplacement

```mermaid
sequenceDiagram
 participant S as SRA5
 participant M as Moteur
 participant P as Palette
 S->>M: move circle position_ref
 P->>M: Click source 200 180
 P->>M: Click destination 400 300
 M->>P: Move cercle 200 180 vers 400 300
 P->>P: sélectionner une candidate et déplacer
```

### Copie de couleur

```mermaid
sequenceDiagram
 participant S as SRA5
 participant M as Moteur
 participant P as Palette
 S->>M: create rectangle color_ref
 P->>M: Click source 200 180
 M->>P: GetColor 200 180 RequestId 1
 P-->>M: ColorAt RequestId 1 rouge
 M->>P: Create rectangle 400 300 rouge
```

### Couleur et position

```mermaid
sequenceDiagram
 participant S as SRA5
 participant M as Moteur
 participant P as Palette
 S->>M: create triangle color_ref position_ref
 P->>M: Click source couleur 200 180
 P->>M: Click destination 500 350
 M->>P: GetColor 200 180 RequestId 2
 P-->>M: ColorAt RequestId 2 bleu
 M->>P: Create triangle 500 350 bleu
```

### Expiration

```mermaid
sequenceDiagram
 participant S as SRA5
 participant M as Moteur
 S->>M: create circle position_ref
 M->>M: attente du pointage
 Note over M: plus de 8 secondes depuis la première entrée
 M->>M: tick et réinitialisation sans commande
```

## 7. Implémentation

Python concentre l'analyse des messages, la synchronisation et la logique de dialogue. Processing dessine les formes et effectue les tests de collision sur ses propres objets. Ivy fournit un bus commun local ; les callbacks déposent les messages dans des files, afin que le traitement de l'interface et celui du contrôleur restent séquentiels dans leurs boucles respectives. SRA5 émet une représentation sémantique structurée à partir de la grammaire fournie ; OneDollarIvy reconnaît des tracés préalablement appris.

La recherche de couleur évite une attente bloquante : le contrôleur prépare une requête, l'adaptateur l'envoie, puis transmet la réponse correspondante. Un identifiant étranger est ignoré ; une couleur absente ou ambiguë annule la création. Les entrées utilisateur pendant l'attente sont ignorées. La règle des deux modalités empêche l'exécution d'une commande uniquement vocale ou gestuelle. La palette refuse un déplacement lorsqu'il n'existe pas exactement un objet compatible sous le clic source.

## 8. Validation expérimentale

Les résultats suivants sont fournis par les auteurs des essais, réalisés manuellement sous Windows. Les captures illustrent les essais et ne mesurent ni taux de réussite ni performance statistique. Les tests automatisés sont distincts des essais des applications réelles.

| Scénario | Résultat rapporté | Niveau |
| --- | --- | --- |
| Suite `python -m pytest -q` | 131 réussis sous Python 3.12 | Automatisé : unités et intégration Ivy simulée |
| Cercle rouge, voix et clic | Créé au point désigné | SRA5 réel et palette Processing |
| Formes bleues ou vertes | Couleur demandée appliquée | SRA5 réel et palette Processing |
| Déplacement, deux clics | Forme déplacée, couleur conservée | SRA5 réel et palette Processing |
| Copie de couleur | GetColor puis ColorAt, rectangle créé avec la couleur | Intégration Ivy et applications réelles |
| Couleur et destination | Triangle créé à destination avec couleur source | Intégration Ivy et applications réelles |
| Reconnaissance d'un cercle | Score observé 0,88 | OneDollarIvy réel, cercle seulement |
| « Crée » et geste cercle | Cercle créé | SRA5, OneDollarIvy et Processing réels |
| Ambiguïtés, délais et contradictions | Comportements testés automatiquement ; essais manuels de robustesse non rapportés | Automatisé uniquement |

![Essai voix et geste](../screenshots/01_fusion_voix_geste.png)

*Figure 1 — Essai de fusion voix et geste : le geste de cercle est reconnu pour compléter l'action vocale.*

![Essai voix et pointage](../screenshots/02_fusion_voix_pointage.png)

*Figure 2 — Création avec parole et pointage dans la palette.*

![Essai de copie de couleur](../screenshots/03_copie_couleur.png)

*Figure 3 — Copie de la couleur désignée vers une nouvelle forme.*

![Essai combinant couleur et position](../screenshots/04_fusion_trois_informations.png)

*Figure 4 — Création combinant forme, couleur source et destination désignée.*

![Palette avant déplacement](../screenshots/05_deplacement_avant.png)

*Figure 5 — Palette avant le déplacement de la forme sélectionnée.*

![Palette après déplacement](../screenshots/06_deplacement_apres.png)

*Figure 6 — Palette après déplacement ; la couleur de la forme est conservée.*

## 9. Limites et améliorations

L'ordre des clics est conventionnel : source puis destination, y compris pour couleur et position. Le délai fixe ne s'adapte ni à l'utilisateur ni à la latence des reconnaisseurs. Une contradiction entraîne une annulation sans question de clarification. En cas de superposition, le déplacement est refusé si plusieurs objets satisfont les filtres ; la copie de couleur renvoie une ambiguïté dès que plusieurs objets sont sous le point. Une couleur autre que les trois valeurs exactes n'est pas récupérable. La référence de couleur n'est prise en charge que pour la création et ne se combine pas à une référence de cible ou une couleur nommée. La reconnaissance reste tributaire des modèles, du microphone et des conditions d'utilisation. Une étude de robustesse manuelle et une clarification interactive seraient des prolongements utiles, sans être considérées ici comme réalisées.

## 10. Conclusion

Le moteur relie les reconnaisseurs à une palette par Ivy et combine les événements dans un dialogue temporel. Les essais rapportés couvrent la création, le déplacement, la copie de couleur et un geste cercle, tandis que les tests automatisés exercent également les cas de contrôle. L'architecture sépare les modalités de la décision et de l'exécution, tout en laissant visibles les limites de sélection et de temporalité.

Références : [énoncé UPSSITECH](https://github.com/truillet/upssitech/blob/master/SRI/5A/IHM/TP/lab3-5_fusion.md) ; R. A. Bolt, [« Put-That-There »](https://doi.org/10.1145/965105.807503), 1980 ; [Ivy](https://github.com/truillet/ivy).
