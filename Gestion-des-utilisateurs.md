Quand un membre à le role "gestion des utilisateurs" il peut : 

## Consulter la liste des membres

À partir de cette page, on peut consulter toutes les fiches de membres et les modifier
On peut aussi, avec l'outil de filtre, trier les membres en fonction de plusieurs caractéristiques, exporter un fichier CSV ou encore leur envoyer un mail.

## Voir la fiche d'un membre

Un membre peut avoir 1 ou plusieurs bénéficiaires (paramètre `maximum_nb_of_beneficiaries_in_membership`)

![image](https://github.com/elefan-grenoble/gestion-compte/assets/7147385/5663c8ee-5010-4c62-b45d-c199718173bb)

## Enregistrer des adhésions
Sur cette page, plusieurs options sont possibles :
* Enregistrer un nouvelle adhésion en remplissant tous les champs de la fiche.
* Faire une adhésion rapide : on renseigne seulement une adresse email et le paiement, ensuite c'est le membre qui rempli sa fiche.
* Éditer un adhérent
* Relancer les adhésions expirés (l'expiration est paramétrable)
* Ajouter un post-it : cela permet d'informer les personnes qui font les adhésions.

## Créer un utilisateur non-membre

Exemple ci-dessous pour un compte non-membre admin. Mot de passe à réinitialiser lors de la première connexion.

```
INSERT INTO fos_user (username, username_canonical, email, email_canonical, enabled, password, roles) VALUES ('prenom', 'prenom', 'prenom.nom@example.com', 'prenom.nom@example.com', 1, 'password', 'a:1:{i:0;s:10:"ROLE_ADMIN";}');
```