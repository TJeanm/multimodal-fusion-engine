# Automate de dialogue

Le contrôleur `DialogueController` reçoit des `InputEvent` normalisés et renvoie zéro ou une `PaletteCommand`. La réception d'une couleur passe séparément par `on_color_result`. Le buffer conserve les événements récents ; les valeurs sémantiques sont déduites de ces événements.

```mermaid
stateDiagram-v2
 [*] --> IDLE
 IDLE --> COLLECTING: premier événement stocké
 COLLECTING --> COLLECTING: contexte incomplet cohérent
 COLLECTING --> COLOR_LOOKUP: création avec référence couleur complète
 COLLECTING --> IDLE: commande complète ou contradiction ou expiration
 COLOR_LOOKUP --> COLOR_LOOKUP: entrée utilisateur ou réponse avec mauvais identifiant ignorée
 COLOR_LOOKUP --> IDLE: réponse correspondante ou expiration
```

| État | Événement et condition | Action / état suivant |
| --- | --- | --- |
| IDLE | entrée parole, geste ou clic | Démarre l'horloge, stocke et évalue immédiatement ; COLLECTING, ou autre état si déjà complet |
| IDLE | tick ou réponse couleur | Aucun effet |
| COLLECTING | entrée cohérente incomplète | Stocke et reste COLLECTING |
| COLLECTING | action, forme ou couleurs parlées contradictoires | Vide le contexte, conserve un motif de rejet ; IDLE |
| COLLECTING | création ou déplacement valide | Retourne la commande et réinitialise ; IDLE |
| COLLECTING | création avec référence couleur et clics requis | Prépare une requête identifiée ; COLOR_LOOKUP ; l'adaptateur l'envoie |
| COLLECTING | tick après échéance | Réinitialise ; IDLE |
| COLOR_LOOKUP | entrée avant échéance | Ignorée |
| COLOR_LOOKUP | réponse à un autre identifiant | Ignorée, requête maintenue |
| COLOR_LOOKUP | réponse correspondante valide | Crée avec la couleur, réinitialise ; IDLE |
| COLOR_LOOKUP | réponse correspondante invalide | Rejette et réinitialise ; IDLE |
| COLOR_LOOKUP | tick ou réponse après échéance | Réinitialise ; IDLE |
| COLLECTING ou COLOR_LOOKUP | nouvelle entrée après échéance | Réinitialise puis traite cette entrée comme premier événement d'un nouveau dialogue |

La fenêtre fixe commence au premier événement et expire lorsque `now - started_at > window_s` : 4 s par défaut dans les constructeurs, 8 s dans l'adaptateur. Le buffer expire séparément les événements de plus de `window_s`. Un tick permet l'expiration sans entrée ; le compteur de requêtes survit aux réinitialisations.

Une création ordinaire exige action et forme uniques, au moins deux modalités contributives et un clic si `position_ref` est demandé ; sinon la position par défaut est `(400, 300)`. Un déplacement exige une forme ou `target_ref`, deux clics source puis destination et deux modalités. Pour une création avec `color_ref`, le premier clic désigne la source de couleur ; si `position_ref` est aussi présent, le deuxième désigne la destination. Sans référence de position, la destination est la position par défaut. La requête couleur n'est pas lancée pour un déplacement, avec `target_ref`, ou en présence simultanée d'une couleur nommée. Ces contextes restent incomplets jusqu'à expiration. La palette traite les sélections ambiguës ; aucune clarification interactive n'est implémentée.
