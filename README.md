# Moteur de fusion multimodale

Ce TP d'interaction multimodale d'UPSSITECH reprend le principe *Put That There* : combiner parole, geste et pointage pour créer et déplacer des formes dans une palette. Le moteur Python associe les événements reçus sur Ivy dans une fenêtre temporelle, vérifie leur cohérence et émet des commandes vers Processing. Il prend en charge les cercles, rectangles, triangles et losanges, les couleurs rouge, vert et bleu, le déplacement, les références déictiques et la copie de couleur.

## Architecture

```mermaid
flowchart LR
 S[SRA5] --> I[Bus Ivy]
 G[OneDollarIvy] --> I
 P[Palette Processing] -->|clic et réponse couleur| I
 I --> A[Adaptateur Python]
 A --> B[Buffer temporel]
 B --> D[Contrôleur de dialogue]
 D -->|commande ou requête couleur| A
 A --> I
 I -->|commande ou requête couleur| P
```

L'adaptateur normalise les messages et sérialise leur traitement. La palette répond aux requêtes de couleur de façon asynchrone. Voir [le contrat](docs/interface_contract.md), [l'automate](docs/fsm.md) et [le rapport](report/rapport_final.md).

## Installation sous Windows

Installer Python 3.12, Git et [Processing 4](https://processing.org/download). Dans PowerShell :

```powershell
git clone https://github.com/TJeanm/multimodal-fusion-engine.git
cd multimodal-fusion-engine
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Les sketches `tools/Palette/Palette.pde` et `tools/OneDollarIvy/OneDollarIvy.pde` utilisent chacun le JAR Ivy fourni dans leur dossier `code/`. SRA5 pour Windows et ses bibliothèques sont dans `tools/sra5/` ; `sra5_on.bat` charge `fusion_sra5_sapi.grxml`. Configurer un microphone et la reconnaissance vocale Windows. Les applications doivent utiliser le bus `127.255.255.255:2010` et pouvoir communiquer localement.

## Lancement

1. Dans le dossier du dépôt, démarrer le moteur :

   ```powershell
   .\.venv\Scripts\python.exe -m fusion_engine.ivy_adapter
   ```

2. Ouvrir `tools/Palette/Palette.pde` dans Processing 4 et cliquer sur Run. La palette démarre en mode Fusion ; `V` bascule vers le mode local de débogage.
3. Dans un autre terminal :

   ```powershell
   .\tools\sra5\sra5_on.bat
   ```

4. Ouvrir `tools/OneDollarIvy/OneDollarIvy.pde` dans Processing et cliquer sur Run. Appuyer sur `I` pour importer les fichiers de `data/templates`, puis `R` pour reconnaître. `L` permet d'apprendre un geste et `E` d'exporter les modèles.
5. Pour les tests :

   ```powershell
   .\.venv\Scripts\python.exe -m pytest -q
   ```

## Utilisation

- « Crée un cercle rouge ici », puis cliquer dans la palette : création à cet endroit. Le clic peut précéder la parole.
- Dire « Crée », puis dessiner un cercle reconnu dans OneDollarIvy : création à la position par défaut `(400, 300)` si aucune position n'est demandée.
- « Déplace ce cercle ici », puis cliquer sur la source et sur la destination : la palette conserve la couleur de l'objet.
- « Crée un rectangle de cette couleur », puis cliquer sur une forme : sa couleur est récupérée et la nouvelle forme apparaît à la position par défaut.
- « Crée un triangle ici de cette couleur », puis cliquer sur la source de couleur et sur la destination, dans cet ordre.

Chaque commande doit associer au moins deux modalités. La fenêtre de dialogue est de **8 s** dans l'adaptateur ; les constructeurs `DialogueController` et `FusionBuffer` utilisés directement valent **4 s** par défaut. La limite est calculée depuis le premier événement et n'est pas prolongée par les suivants ; elle inclut l'attente de la réponse couleur.

## Messages Ivy

| Source / destination | Exemple |
| --- | --- |
| SRA5 | `sra5 Parsed=action=create shape=circle color=red position_ref=true Confidence=0.95 NP=0 Num_A=0` |
| OneDollarIvy | `OneDollarIvy Template=Cercle Confidence=0.88` |
| Palette vers moteur | `Palette Click X=200 Y=180` |
| Moteur vers palette | `Fusion Create=cercle X=200 Y=180 Color=rouge` |
| Moteur vers palette | `Fusion Move Shape=cercle FromX=200 FromY=180 ToX=400 ToY=300` |
| Moteur vers palette | `Fusion GetColor X=200 Y=180 RequestId=1` |
| Palette vers moteur | `Palette ColorAt RequestId=1 Color=rouge` |

`Color` est facultatif pour Create et Move. Une recherche peut répondre `none` ou `ambiguous`. Le contrat précise les formats et les restrictions.

## Validation et limites

L'utilisateur rapporte **131 tests automatisés réussis** sous Windows/Python 3.12 et des essais manuels réels de création, déplacement, copie de couleur, combinaison de références et voix + geste ; seul le geste cercle est explicitement validé (score observé 0,88). Ces résultats ne constituent pas une mesure de performance. Le rapport distingue ces essais des cas automatisés et des tests de robustesse manuels non exécutés.

L'ordre des clics est conventionnel. Les contradictions annulent le dialogue, sans clarification interactive. Les objets superposés peuvent rendre une sélection ambiguë ; la palette refuse alors le déplacement ou retourne `ambiguous`. La copie de couleur concerne la création, pas le déplacement, et seules les couleurs exactes prises en charge sont reconnues. La qualité dépend des reconnaisseurs et la fenêtre est fixe.

## Références

- [Énoncé pédagogique UPSSITECH](https://github.com/truillet/upssitech/blob/master/SRI/5A/IHM/TP/lab3-5_fusion.md)
- [Ivy et outils pédagogiques](https://github.com/truillet/ivy), [OneDollarIvy](https://github.com/truillet/OneDollarIvy)
- R. A. Bolt, [« Put-That-There »](https://doi.org/10.1145/965105.807503), 1980.
- [Fusion Engines for Multimodal Input: A Survey](https://iihm.imag.fr/publs/2009/FinalSurvey.pdf), 2009.
