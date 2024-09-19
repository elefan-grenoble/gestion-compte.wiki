## Introduction

## Fonctionnalités par rôle

### Gestion des utilisateurs (ROLE_USER_MANAGER)

> Inscription de nouveaux membres et leur gestion dans le répertoire.

Quand un membre à le role "gestion des utilisateurs" il peut : 

#### Consulter la liste des membres

À partir de cette page, on peut consulter toutes les fiches de membres et les modifier
On peut aussi, avec l'outil de filtre, trier les membres en fonction de plusieurs caractéristiques, exporter un fichier CSV ou encore leur envoyer un mail.

#### Voir la fiche d'un membre

Un membre peut avoir 1 ou plusieurs bénéficiaires (paramètre `maximum_nb_of_beneficiaries_in_membership`)

![image](https://github.com/elefan-grenoble/gestion-compte/assets/7147385/5663c8ee-5010-4c62-b45d-c199718173bb)

## Enregistrer des adhésions
Sur cette page, plusieurs options sont possibles :
* Enregistrer un nouvelle adhésion en remplissant tous les champs de la fiche.
* Faire une adhésion rapide : on renseigne seulement une adresse email et le paiement, ensuite c'est le membre qui rempli sa fiche.
* Éditer un adhérent
* Relancer les adhésions expirés (l'expiration est paramétrable)
* Ajouter un post-it : cela permet d'informer les personnes qui font les adhésions.

## Gestion des créneaux & de la semaine type (ROLE_SHIFT_MANAGER)

### Gestion des créneaux

Un membre qui a ce rôle peut gérer les créneaux et créer [[un créneau ponctuel|https://github.com/elefan-grenoble/gestion-compte/wiki/Organisation-des-cr%C3%A9neaux#les-cr%C3%A9neaux-ponctuels]]. Il peut aussi gérer la [[semaine type|https://github.com/elefan-grenoble/gestion-compte/wiki/Gestion-de-la-semaine-type]].

Depuis la page de gestion des créneaux il est possible de :
* consulter les personnes inscrites
* inscrire/retirer des membres
* Supprimer un créneau
* Envoyer un mail aux personnes inscrites sur le créneau

L'outil de filtre permet aussi de consulter les semaines précédentes du planning.

![image](https://github.com/elefan-grenoble/gestion-compte/assets/7147385/979196c4-0e18-4b0c-bb32-e555b9d84f75)

### Gestion de la semaine type

C'est là que sont défini le calendrier hebdomadaire des créneaux, qui seront ensuite générés grâce à la commande `ShiftGenerateCommand.php`.

Il est possible d'avoir des créneaux différents par semaines, si le paramètre `cycle_type` est égal à `abcd`.

Il est possible d'avoir des membres inscrits à ces créneaux (notion de "créneau fixe"), et donc automatiquement inscrit lors de la génération des créneaux, grâce au paramètre `use_fly_and_fixed`

![Screenshot from 2023-09-17 10-28-33](https://github.com/elefan-grenoble/gestion-compte/assets/7147385/5cc8d203-4814-4f5b-ad96-27ad4ee0eed3)

## Gestion des procédures/nouveautés (ROLE_PROCESS_MANAGER)

Cet outil permet à ceux qui ont le rôle gestion des procédures d'annoncer sur une page dédié les nouveautés.

Celles-ci génère aussi des notifications sur la page afin d'indiquer les dernières nouveautés.

## Gestion finance (ROLE_FINANCE_MANAGER)

> Permet de consulter les adhésions.

Ce rôle permet d’accéder à deux interfaces : 

### Gérer les adhésions/réadhésions

Sont affichés ici, filtré selon la date de saisie, les adhésions enregistré.
Par contre, il n'est pas possible d'en faire un export. Un autre outil, Adminer, le permet facilement.

### Paiement HelloAsso

Si vous collecter les adhésions avec Helloasso, son API permet d'enregistrer les paiements. Voir section [[superadmin]] pour plus de détails.

## Administrateur (ROLE_ADMIN)

> Actions sensibles comme la génération de créneaux.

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

Page d'administration

![image](https://github.com/elefan-grenoble/gestion-compte/assets/7147385/08f0871d-3ca4-4d29-8381-f24c7c07d709)

## Super Admin (ROLE_SUPER_ADMIN)

> Options supplémentaires pour configurer l'outil et ajouter des rôles.

Ce rôle est unique et il se paramètre à partir du fichier de config.
Il permet toutes les fonctionnalités et en plus de :

* Importer/exporter les membres
* Créé des événements
* Ajouter un admin et consulter la liste des admins
* Gérer les clients oauth
* Ajouter les liens depuis le menu 

