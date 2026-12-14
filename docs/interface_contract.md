# Contrat des interfaces

## Entrées

Le parseur accepte `Palette Click X=<entier positif ou nul> Y=<entier positif ou nul>`, `OneDollarIvy Template=<nom> Confidence=<score>` et `sra5 Parsed=<sémantique> Confidence=<score>`, éventuellement suivi de `NP=<entier> Num_A=<entier>`. Le score doit être entre 0 et 1 ; le séparateur décimal peut être une virgule. Un message invalide ou un modèle inconnu est ignoré. La sémantique contient des champs facultatifs `action`, `shape`, `color`, `position_ref`, `color_ref`, `target_ref`. Les alias français sont normalisés.

`InputEvent` est une dataclass immuable : `modality` (`speech`, `gesture`, `pointing`), `kind` (`speech.command`, `gesture.recognized`, `pointing.click`), `payload` (dictionnaire), `received_at` (horloge monotone), `confidence` facultative. Les clics portent `x` et `y`; les événements sémantiques portent les champs reconnus. En interne les formes sont `circle`, `rectangle`, `triangle`, `diamond` et les couleurs `red`, `green`, `blue`. `any` désigne une cible de déplacement non typée.

## Sorties

`PaletteCommand` est une dataclass immuable : `action`, `shape`, `x`, `y`, `color` facultatif, `from_x` et `from_y` facultatifs. L'adaptateur traduit les noms en français :

```text
Fusion Create=<cercle|rectangle|triangle|losange> X=<x> Y=<y> [Color=<rouge|vert|bleu>]
Fusion Move Shape=<cercle|rectangle|triangle|losange|any> FromX=<x> FromY=<y> ToX=<x> ToY=<y> [Color=<rouge|vert|bleu>]
Fusion GetColor X=<x> Y=<y> RequestId=<id>
Palette ColorAt RequestId=<id> Color=<rouge|vert|bleu|none|ambiguous>
```

Les crochets décrivent un champ optionnel et ne sont pas transmis. `ColorLookupRequest` contient `request_id`, `x`, `y`. L'adaptateur envoie la requête préparée par le contrôleur et convertit la réponse en couleur interne ; un identifiant différent est ignoré, une réponse correspondante invalide ou tardive ne produit pas de commande. Les callbacks Ivy alimentent une file consommée séquentiellement.

La palette teste toutes les formes sous le point source. Pour un déplacement elle applique aussi les filtres de forme et de couleur, et exige exactement une candidate ; zéro ou plusieurs candidates sont refusées. Pour une recherche de couleur, zéro objet ou une couleur non reconnue donne `none`, plusieurs objets donnent `ambiguous`. Les formes superposées ne sont pas départagées automatiquement. Les coordonnées sont des pixels de la palette.

Les scénarios de base ont été validés manuellement selon les observations fournies ; les cas d'erreur sont couverts par des tests automatisés, sans prétendre qu'ils ont tous été essayés manuellement. Clarification interactive, recherche de couleur pour déplacement et résolution plus riche des superpositions restent des améliorations possibles. Voir [fsm.md](fsm.md) et le [rapport](../report/rapport_final.md).
