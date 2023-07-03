
# Symfony  console Commands

Auteur: Sylvain Martin
Date: 31-jul-2022

- [[#Clear the cache|Clear the cache]]
- [[#Anonymizing the data base|Anonymizing the data base]]
- [[#Dumping the asset|Dumping the asset]]
- [[#User management|User management]]
	- [[#User management#Introduction|Introduction]]
	- [[#User management#List of commands|List of commands]]


## Clear the cache
```shell
php bin/console cache:clear
```

## Anonymizing the data base 
A script helps to anonymizing the database by replacing the first and last name, the email, the physical address (street, zip code and city) and the phone number of each beneficiary. But it does not change the message text exchanged with the beneficiaries.
The script also updates the Commission table (name and description)

```shell
php bin/console app:anonymize
```

## Dumping the asset
The application use [assetic](https://symfony.com/doc/3.4/frontend/assetic/asset_management.html#assetic-including-css) to manage static assets (like js, and css files). to 'dump' them (meaning to install them at the right place). one should execute the following command:

```shell
# --env=prod --no-debug for prod
php bin/console assetic:dump --env=prod --no-debug
```

to install new assets from the bundles web assets (under a public directory ``src/AppBundle/Resources/public

```shell
php bin/console assets:install                           
```


## User management

### Introduction
The users are manage by [FOSUserBundle](https://github.com/FriendsOfSymfony/FOSUserBundle). The documentation can be found [here](https://github.com/FriendsOfSymfony/FOSUserBundle/tree/master/Resources/doc).
the most useful Symfony console commands in dev mod are:

```shell
# Activate an unser manualy (with out needed a confirmation email) 
php bin/console fos:user:activate $username

# change a user password
php bin/console fos:user:change-password $username newp@ssword
```

### List of commands
| command                        | Description                            |
| -------------------------------| -------------------------------------- |
|fos:oauth-server:clean          |  Clean expired tokens                  |
|fos:oauth-server:create-client  |  Creates a new client                  |
|fos:user:activate               |  Activate a user                       |
|fos:user:change-password        |  Change the password of a user         |
|fos:user:create                 |  Create a user                         |
|fos:user:deactivate             |  Deactivate a user                     |
|fos:user:demote                 |  Demote a user by removing a role      |
|fos:user:promote                |  Promotes a user by adding a role      |   

## Loggin server:

To follow logs in real time, execute the following command:  
```shell
bin/console server:log -vv`
```

## Misc

```bash
sudo su -l www-data -s /bin/bash

```

