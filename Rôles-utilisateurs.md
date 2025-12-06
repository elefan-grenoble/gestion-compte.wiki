<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Introduction](#introduction)
- [Liste des rôles](#liste-des-r%C3%B4les)
- [Gérer les rôles](#g%C3%A9rer-les-r%C3%B4les)
- [Fonctionnalités par rôle](#fonctionnalit%C3%A9s-par-r%C3%B4le)
  - [Gestion des adhésions (ROLE_USER_VIEWER)](#gestion-des-adh%C3%A9sions-role_user_viewer)
  - [Gestion des utilisateurs (ROLE_USER_MANAGER)](#gestion-des-utilisateurs-role_user_manager)
    - [Consulter la liste des membres](#consulter-la-liste-des-membres)
    - [Voir la fiche d'un membre](#voir-la-fiche-dun-membre)
- [Enregistrer des adhésions](#enregistrer-des-adh%C3%A9sions)
- [Gestion des créneaux & de la semaine type (ROLE_SHIFT_MANAGER)](#gestion-des-cr%C3%A9neaux--de-la-semaine-type-role_shift_manager)
  - [Gestion des créneaux](#gestion-des-cr%C3%A9neaux)
  - [Gestion de la semaine type](#gestion-de-la-semaine-type)
- [Gestion finance (ROLE_FINANCE_MANAGER)](#gestion-finance-role_finance_manager)
  - [Gérer les adhésions/réadhésions](#g%C3%A9rer-les-adh%C3%A9sionsr%C3%A9adh%C3%A9sions)
  - [Paiement HelloAsso](#paiement-helloasso)
- [Gestion des procédures/nouveautés (ROLE_PROCESS_MANAGER)](#gestion-des-proc%C3%A9duresnouveaut%C3%A9s-role_process_manager)
- [Administrateur (ROLE_ADMIN)](#administrateur-role_admin)
- [Super Admin (ROLE_SUPER_ADMIN)](#super-admin-role_super_admin)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Introduction

||Image|Détails|
|---|---|---|
|Hiéarachie des rôles|![image](https://github.com/user-attachments/assets/85c0735a-2101-4141-b2de-36d0ca46699a)|10/2022<br>(les bulles vertes correspondent au fonctionnement de l'elefan)|

## Liste des rôles

Voir la liste dans `app/config/security.yml`

|Rôle|Détails|
|-|-|
|ROLE_ADMIN_PANEL|s:16|
|ROLE_USER_VIEWER|s:16|
|ROLE_USER_MANAGER|s:17|
|ROLE_SHIFT_MANAGER|s:18|
|ROLE_FINANCE_MANAGER|s:20|
|ROLE_ADMIN|s:10|
|ROLE_SUPER_ADMIN|s:16|
|ROLE_OAUTH_LOGIN|s:16|

## Gérer les rôles

Ils peuvent être donnés via l'entité `Formation`.
Et visualisé dans la page "Liste des formations".

Exemple de requête SQL
```
UPDATE formation SET roles = 'a:2:{i:0;s:17:"ROLE_USER_MANAGER";i:1;s:20:"ROLE_PROCESS_MANAGER";}' WHERE id = 30;
```
- 'id' de la formation
- 'a:2' nombre de roles
- 'i:0', 'i:1' position
- 's:17' longueur du nom du rôle

## Fonctionnalités par rôle

### Gestion des adhésions (ROLE_USER_VIEWER)

|Page|Image|Détails|
|---|---|---|
|/admin|![image](https://github.com/user-attachments/assets/6bd0271d-195a-4a43-8590-2b58bfbeea6d)|10/2022|

### Gestion des utilisateurs (ROLE_USER_MANAGER)

> Inscription de nouveaux membres et leur gestion dans le répertoire.

|Page|Image|Détails|
|---|---|---|
|/admin|![image](https://github.com/user-attachments/assets/1a1575b8-c03f-4d91-9bca-2c1611ee16a5)|10/2022|
|/member/:member_number|![image](https://github.com/elefan-grenoble/gestion-compte/assets/7147385/5663c8ee-5010-4c62-b45d-c199718173bb)|2023 ?|

Quand un membre à le role "gestion des utilisateurs" il peut : 

#### Consulter la liste des membres

À partir de cette page, on peut consulter toutes les fiches de membres et les modifier
On peut aussi, avec l'outil de filtre, trier les membres en fonction de plusieurs caractéristiques, exporter un fichier CSV ou encore leur envoyer un mail.

#### Voir la fiche d'un membre

Un membre peut avoir 1 ou plusieurs bénéficiaires (paramètre `maximum_nb_of_beneficiaries_in_membership`)

## Enregistrer des adhésions
Sur cette page, plusieurs options sont possibles :
* Enregistrer un nouvelle adhésion en remplissant tous les champs de la fiche.
* Faire une adhésion rapide : on renseigne seulement une adresse email et le paiement, ensuite c'est le membre qui rempli sa fiche.
* Éditer un adhérent
* Relancer les adhésions expirés (l'expiration est paramétrable)
* Ajouter un post-it : cela permet d'informer les personnes qui font les adhésions.

## Gestion des créneaux & de la semaine type (ROLE_SHIFT_MANAGER)

> Un membre qui a ce rôle peut gérer les créneaux et créer [[un créneau ponctuel|Organisation-des-créneaux#générer-des-créneaux]]. Il peut aussi gérer [[la semaine type|La-semaine-type]]

|Page|Image|Détails|
|---|---|---|
|/admin|![image](https://github.com/user-attachments/assets/df0a101a-dac3-4f45-97c0-50994e4afa16)|10/2022|
|/booking/admin|![image](https://github.com/elefan-grenoble/gestion-compte/assets/7147385/979196c4-0e18-4b0c-bb32-e555b9d84f75)|2023 ?|

### Gestion des créneaux

Depuis la page de gestion des créneaux il est possible de :
* consulter les personnes inscrites
* inscrire/retirer des membres
* Supprimer un créneau
* Envoyer un mail aux personnes inscrites sur le créneau

L'outil de filtre permet aussi de consulter les semaines précédentes du planning.

### Gestion de la semaine type

Voir [[La semaine type|La-semaine-type]]

## Gestion finance (ROLE_FINANCE_MANAGER)

> Permet de consulter les adhésions.

|Page|Image|Détails|
|---|---|---|
|/admin|![image](https://github.com/user-attachments/assets/cf0528e7-aeec-46c1-a641-44219d9335ab)|10/2022|

Ce rôle permet d’accéder à deux interfaces :

### Gérer les adhésions/réadhésions

Sont affichés ici, filtré selon la date de saisie, les adhésions enregistré.
Par contre, il n'est pas possible d'en faire un export. Un autre outil, Adminer, le permet facilement.

### Paiement HelloAsso

Si vous collecter les adhésions avec Helloasso, son API permet d'enregistrer les paiements. Voir section [[superadmin]] pour plus de détails.

## Gestion des procédures/nouveautés (ROLE_PROCESS_MANAGER)

|Page|Image|Détails|
|---|---|---|
|/admin|![image](https://github.com/user-attachments/assets/956429c7-33ea-4955-b0c1-3143d54801e5)|10/2022|

Cet outil permet à ceux qui ont le rôle gestion des procédures d'annoncer sur une page dédié les nouveautés.

Celles-ci génère aussi des notifications sur la page afin d'indiquer les dernières nouveautés.

## Administrateur (ROLE_ADMIN)

> Actions sensibles comme la génération de créneaux.

|Page|Image|Détails|
|---|---|---|
|/admin|![image](https://github.com/user-attachments/assets/35e5d759-cb84-45a5-9cdc-c5eb72689f71)|10/2022|
|/admin|![image](https://github.com/elefan-grenoble/gestion-compte/assets/7147385/08f0871d-3ca4-4d29-8381-f24c7c07d709)|2023 ?|

Ce rôle cumule tous les précédents : gestions de membres, des nouveautés et des finances.

Il permet certaines fonctionnalités en plus : 
* Gérer les commissions et les formations
* joindre deux comptes
* Organiser les créneaux : [[voir fonctionnement ici|https://github.com/elefan-grenoble/gestion-compte/wiki/Organisation-des-cr%C3%A9neaux]]
* Voir les codes du boitier à clefs
* Voir les événements passés et les procurations, mais pas créer d'événement
* Générer un widget
* Configurer les contenus dynamiques
  * le message qui s'affiche lorsque les membres présentent leur badge
  * l'email de rappel d'un créneau
  * l'email de bienvenu
  * [[Modifier la page d'accueil]]
* Créé des modèles d'email.

## Super Admin (ROLE_SUPER_ADMIN)

> Options supplémentaires pour configurer l'outil et ajouter des rôles.

|Page|Image|Détails|
|---|---|---|
|/admin|![image](https://github.com/user-attachments/assets/0e1f3333-d03f-40e7-8e2c-71c4093546ef)|10/2022|

Ce rôle est unique et il se paramètre à partir du fichier de config.
Il permet toutes les fonctionnalités et en plus de :

* Importer/exporter les membres
* Créé des événements
* Ajouter un admin et consulter la liste des admins
* Gérer les clients oauth
* Ajouter les liens depuis le menu 

