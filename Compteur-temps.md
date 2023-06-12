## En quelques mots

Chaque compte-membre a un compteur temps. Il récapitule tous les créneaux effectués par cycle.

|Récapitulatif sur son espace membre|En détails|
|---|---|
|![image](https://github.com/elefan-grenoble/gestion-compte/assets/7147385/d69b2dc1-0537-446e-9165-90acef526cc5)|![image](https://github.com/elefan-grenoble/gestion-compte/assets/7147385/c7efbfcb-789a-49ca-9786-dee6e8eb73e7)|

## Comment ca se passe

### Les paramètres

Le comportement du compteur temps peut varier en fonction des paramètres choisis par l'épicerie.

|Paramètre|Détail|Exemple de valeur|
|---|---|---|
|`due_duration_by_cycle`|Le nombre d'heures de bénévolat nécessaires par cycle|`180` (3h)|
|`use_card_reader_to_validate_shifts`|Les créneaux sont-ils validés par une badgeuse (ou similaire) ? Si `true`, un créneau est considéré comme validé si il a bien été effectué|`true` `false`|
|`use_time_log_saving`|La possibilité de mettre du "temps" de côté (épargne). Voir l'issue [#684](https://github.com/elefan-grenoble/gestion-compte/issues/684)|`true` `false`|

### Les actions

#### Si l'épicerie ne valide pas les créneaux

`use_card_reader_to_validate_shifts = false`

|Action|Effet|Détails techniques|
|---|---|---|
|Réservation d'un créneau (par un membre ou un admin)|le compteur temps est incrémenté de la durée du créneau|1.&nbsp;`shift_book` ou `shift_book_admin`<br>2.&nbsp;`ShiftBookedEvent`<br>3.&nbsp;`TimeLogEventListener:onShiftBooked`<br>4.&nbsp;`TimeLog::TYPE_SHIFT_VALIDATED`|

#### Si l'épicerie valide les créneaux

`use_card_reader_to_validate_shifts = true`

Comment s'effectue la validation ?
- par une badgeuse (voir le fichier [CardReaderController](https://github.com/elefan-grenoble/gestion-compte/blob/master/src/AppBundle/Controller/CardReaderController.php))
- et/ou via un bouton qui apparait coté admin sur chaque créneau passé ([image](https://github.com/elefan-grenoble/gestion-compte/assets/7147385/9c0d89aa-ff62-4e90-9802-d3214e37515f))
- via un système développé à part (exemple des 400 coops)

|Action|Effet|Détails techniques|
|---|---|---|
|Réservation d'un créneau (par un membre ou un admin)|pas d'action sur le compteur temps|1. `shift_book` ou `shift_book_admin`<br>2. `ShiftBookedEvent`<br>3. `TimeLogEventListener:onShiftBooked`|
|Validation d'un créneau|le compteur temps est incrémenté de la durée du créneau|1.&nbsp;`shift_validate_admin` (ou CardReaderController)<br>2.&nbsp;`ShiftValidatedEvent`<br>3.&nbsp;`TimeLogEventListener:onShiftValidated`<br>4.&nbsp;`TimeLog::TYPE_SHIFT_VALIDATED`|