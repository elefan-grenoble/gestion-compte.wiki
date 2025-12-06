<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Etape 1 : nouvelle adhésion](#etape-1--nouvelle-adh%C3%A9sion)
  - [Via "Nouvelle adhésion"](#via-nouvelle-adh%C3%A9sion)
  - [Via "Nouvelle adhésion réunion d'info"](#via-nouvelle-adh%C3%A9sion-r%C3%A9union-dinfo)
- [Etape 2 : le nouveau membre valide sa pré-adhésion](#etape-2--le-nouveau-membre-valide-sa-pr%C3%A9-adh%C3%A9sion)
- [Etape 3 : finalisation de l'inscription](#etape-3--finalisation-de-linscription)
- [Etape 4 : adhésion via HelloAsso](#etape-4--adh%C3%A9sion-via-helloasso)
- [Informations complémentaires](#informations-compl%C3%A9mentaires)
  - [Paramètres](#param%C3%A8tres)
  - [Je ne suis pas une association](#je-ne-suis-pas-une-association)
  - [Ré-adhésion](#r%C3%A9-adh%C3%A9sion)
  - [Commande app:member:update_payments](#commande-appmemberupdate_payments)
  - [Commande app:member:close](#commande-appmemberclose)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

Parcours utilisateur lors de l'adhésion d'un nouveau membre

## Etape 1 : nouvelle adhésion

### Via "Nouvelle adhésion"

Il faut que le paramètre `registration_manual_enabled` soit égale à `true`.

|Action|Image|
|---|---|
|Aller dans Adminstration > Adhésion > Nouvelle adhésion réunion d'info|![image](https://github.com/elefan-grenoble/gestion-compte/assets/7147385/80825520-15be-4b63-be81-d50f8df8dec5)|
|Il faut ensuite remplir les détails du membre et de son adhésion. Le numéro d'adhérent est un champ libre ici :warning: (mais il y a une vérification pour éviter les doublons)|![image](https://github.com/elefan-grenoble/gestion-compte/assets/7147385/aa1698fb-2ec0-4032-b57e-1ad2bff82f57)|

On peut aller ensuite directement à l'Etape 3.

### Via "Nouvelle adhésion réunion d'info"

|Action|Image|
|---|---|
|Aller dans Adminstration > Adhésion > Nouvelle adhésion réunion d'info|![image](https://github.com/elefan-grenoble/gestion-compte/assets/7147385/c9f44a34-5742-4a2c-9ddd-45645e7c605f)|
|Il faut ensuite renseigner l'e-mail du membre (en haut), puis indiquer si c'est une nouvelle adhésion, ou si l'on souhaite ajouter le bénéficiaire à un compte membre existant (dans le cas de `maximum_nb_of_beneficiaries_in_membership > 1`)|![image](https://github.com/elefan-grenoble/gestion-compte/assets/7147385/3cc31137-ad0c-41ae-a936-3151bf939abb)|
|Un `AnonymousBeneficiary` est créé||

## Etape 2 : le nouveau membre valide sa pré-adhésion

|Action|Image|
|---|---|
|Le nouveau membre apparaît dans la liste des adhésions en attente|![image](https://github.com/elefan-grenoble/gestion-compte/assets/7147385/212900e5-f84e-41df-990c-94de92ab5e2b)|
|Le nouveau membre reçoit un e-mail (`onAnonymousBeneficiaryCreated`) avec un lien pour finaliser son inscription|Objet de l'e-mail : Bienvenue à My Local Coop, tu te présentes ?|
|Il est possible de renvoyer un e-mail au nouveau membre, en cliquant sur le bouton "Relancer" (`onAnonymousBeneficiaryRecall`)|Object de l'e-mail : Bienvenue à My Local Coop, souhaites-tu te présenter ?|
|Cet e-mail contient un lien vers un formulaire pour remplir ses coordonnées||

## Etape 3 : finalisation de l'inscription

E-mail `sendConfirmationEmailMessage` avec un lien pour définir son mot de passe.

à compléter

## Etape 4 : adhésion via HelloAsso

|Action|Image|
|---|---|
|En se connectant sur son compte, le membre qui n'a pas encore adhéré voit un message apparaître|![Screenshot from 2023-09-19 19-13-10](https://github.com/elefan-grenoble/gestion-compte/assets/7147385/52802a07-0f10-4b8e-ac56-2ce4db60681b)<br />![Screenshot from 2023-09-19 19-13-35](https://github.com/elefan-grenoble/gestion-compte/assets/7147385/c5e8939d-61f3-4d3b-93c0-56babdd8ae60)|
|En cliquant sur le lien, il arrive sur une page avec quelques détails|![Screenshot from 2023-09-19 19-15-20](https://github.com/elefan-grenoble/gestion-compte/assets/7147385/e25a81e9-64db-4cd7-82cc-da3749bb4b1c)|
|Le membre adhère via HelloAsso||
|L'adhésion est prise en compte par l'espace membre dans les X minutes||

## Informations complémentaires

### Paramètres

|Paramètre|Détail|Exemple|
|-|-|-|
|registration_duration||'1 year'|
||registration_every_civil_year|true|
|registration_manual_enabled||true|
|helloasso_registration_campaign_url|||
|helloasso_campaign_id|||
|helloasso_api_key|||
|helloasso_api_password|||
|helloasso_api_base_url|||

### Je ne suis pas une association

Pour contourner, mettre une valeur élévée au paramètre `registration_duration`. Par exemple '99 years'.

### Ré-adhésion

Possible seulement à moins de 28 jours de la fin de la dernière adhésion.

### Commande app:member:update_payments

Commande pour récupérér depuis HelloAsso les dernières adhésions.

Avec un paramètre 'delay'.
- exemple : à Grenoble, on a mis '2 day'

### Commande app:member:close

Permet de clôturer les comptes des membres qui n'ont pas réadhéré passée une certaine période.
- exemple : à Grenoble, on lance cette commande avec le paramètre '2 months', pour clôturer les comptes fin février.
