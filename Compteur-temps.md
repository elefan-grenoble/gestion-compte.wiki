<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [En quelques mots](#en-quelques-mots)
- [Comment ca se passe](#comment-ca-se-passe)
  - [Les paramètres](#les-param%C3%A8tres)
  - [Les actions de réservation](#les-actions-de-r%C3%A9servation)
    - [Si l'épicerie ne valide pas les créneaux](#si-l%C3%A9picerie-ne-valide-pas-les-cr%C3%A9neaux)
    - [Si l'épicerie valide les créneaux](#si-l%C3%A9picerie-valide-les-cr%C3%A9neaux)
  - [Les actions à la fin de cycle](#les-actions-%C3%A0-la-fin-de-cycle)
- [Compteur épargne](#compteur-épargne)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## En quelques mots

Chaque compte-membre a un compteur temps. Il joue plusieurs rôles :
- récapituler tous les créneaux effectués par cycle
- à chaque fin de cycle, régulariser les surplus éventuels de bénévolat

|Récapitulatif sur son espace membre|En détails|
|---|---|
|![image](https://github.com/elefan-grenoble/gestion-compte/assets/7147385/d69b2dc1-0537-446e-9165-90acef526cc5)|![image](https://github.com/elefan-grenoble/gestion-compte/assets/7147385/c7efbfcb-789a-49ca-9786-dee6e8eb73e7)|

## Comment ca se passe

> Code : voir surtout [TimeLogEventListener](https://github.com/elefan-grenoble/gestion-compte/blob/master/src/AppBundle/EventListener/TimeLogEventListener.php)

### Les paramètres

Le comportement du compteur temps peut varier en fonction des paramètres choisis par l'épicerie.

|Paramètre|Détail|Exemple de valeur|
|---|---|---|
|`due_duration_by_cycle`|Le nombre d'heures de bénévolat nécessaires par cycle|`180` (3h)|
|`max_time_at_end_of_shift`|à compléter||
|`use_card_reader_to_validate_shifts`|Les créneaux sont-ils validés par une badgeuse (ou similaire) ?<br>-si `true`, un créneau est considéré comme validé si il a bien été effectué (badgé au moment du créneau, ou validé après-coup manuellement dans l'admin)<br>- si `false`, un créneau est considéré comme validé dès l'inscription|`true` `false`|
|`use_time_log_saving`|La possibilité de mettre du "temps validé" de côté (épargne). Voir l'issue [#684](https://github.com/elefan-grenoble/gestion-compte/issues/684)|`true` `false`|

### Les actions de réservation

actions possibles sur un créneau (et impactant le compteur temps) : 
- réserver & libérer
- valider & invalider
- supprimer (impact ?)

#### Si l'épicerie ne valide pas les créneaux

> use_card_reader_to_validate_shifts = false

|Action|Effet|Détails techniques|
|---|---|---|
|Réservation d'un créneau (par un membre ou un admin)|le compteur temps est incrémenté de la durée du créneau|1.&nbsp;`shift_book` ou `shift_book_admin`<br>2.&nbsp;`ShiftBookedEvent`<br>3.&nbsp;`TimeLogEventListener:onShiftBooked`<br>4.&nbsp;`TimeLog::TYPE_SHIFT_VALIDATED`|
|Libération d'un créneau|le log de temps correspondant au créneau initialement réservé est supprimé du compteur temps|1.&nbsp;`shift_free` ou `shift_free_admin`<br>2.&nbsp;`ShiftFreedEvent`<br>3.&nbsp;`TimeLogEventListener:onShiftFreed`<br>4.&nbsp;suppression du log de temps correspondant|
|Suppression d'un créneau|le log de temps correspondant au créneau initialement réservé est supprimé du compteur temps|1.&nbsp;`shift_delete` (ou `bucket_delete`)<br>2.&nbsp;`ShiftDeletedEvent`<br>3.&nbsp;`TimeLogEventListener:onShiftDeleted`|

#### Si l'épicerie valide les créneaux

> use_card_reader_to_validate_shifts = true

Comment s'effectue la validation ?
- par une badgeuse (voir le fichier [CardReaderController](https://github.com/elefan-grenoble/gestion-compte/blob/master/src/AppBundle/Controller/CardReaderController.php))
- et/ou via un bouton qui apparait coté admin sur chaque créneau passé ([image](https://github.com/elefan-grenoble/gestion-compte/assets/7147385/9c0d89aa-ff62-4e90-9802-d3214e37515f))
- via un système développé à part (exemple des 400 coops)

|Action|Effet|Détails techniques|
|---|---|---|
|Réservation d'un créneau (par un membre ou un admin)|pas d'action sur le compteur temps|1. `shift_book` ou `shift_book_admin`<br>2. `ShiftBookedEvent`<br>3. `TimeLogEventListener:onShiftBooked`|
|Libération d'un créneau|le créneau n'a pas encore été effectué, pas d'action sur le compteur temps|1. `shift_free` ou `shift_free_admin`<br>2. `ShiftFreedEvent`<br>3. `TimeLogEventListener:onShiftFreed`|
|Validation d'un créneau|le compteur temps est incrémenté de la durée du créneau|1.&nbsp;`shift_validate_admin` (ou CardReaderController)<br>2.&nbsp;`ShiftValidatedEvent`<br>3.&nbsp;`TimeLogEventListener:onShiftValidated`<br>4.&nbsp;`TimeLog::TYPE_SHIFT_VALIDATED`|
|Invalidation d'un créneau (ça peut arriver)|le compteur temps est décrémenté de la durée du créneau|1.&nbsp;`shift_validate_admin`<br>2.&nbsp;`ShiftInvalidatedEvent`<br>3.&nbsp;`TimeLogEventListener:onShiftInvalidated`<br>4.&nbsp;`TimeLog::TYPE_SHIFT_INVALIDATED`|
|Suppression d'un créneau|si un log de temps correspondant au créneau initialement réservé existe, il est supprimé du compteur temps|1.&nbsp;`shift_delete` (ou `bucket_delete`)<br>2.&nbsp;`ShiftDeletedEvent`<br>3.&nbsp;`TimeLogEventListener:onShiftDeleted`|

### Les actions à la fin de cycle

La commande [CycleStartCommand](https://github.com/elefan-grenoble/gestion-compte/blob/master/src/AppBundle/Command/CycleStartCommand.php) est responsable de créer un `MemberCycleEndEvent` au début du cycle (ou à chaque fin du cycle, ca dépend comment vous voyez les choses :) de chaque membre.

à compléter

## [[Compteur épargne]]