# Development environment installation on Windows (WIP)

Auteur: Sylvain Martin
Date: 31-jul-2022

## 1.1. XAMP (Apache, PHP and MariaDB)

Télécharger XAMPP sur le [site officiel](https://sourceforge.net/projects/xampp/) , l’Espace Membre tourne su PHP7, donc télécharger la dernière sous version de PHP7 (en février 2022, c’est la 7.4.27). Installer là dans C:\\XAMPP

Il est aussi recommander d’ajouter ``C:\xampp\php`` au path de Windows.

## Composer
Then one need composer, The last version of composer seem not working with Symfony 3.4. one way to install the wanted version is to downlead the script directly from the [web site]([https://getcomposer.org/download/](https://getcomposer.org/download/)). one can use  `php composer.phar self-update 2.2.17` to change the composer version.

```shell
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"

php -r "if (hash_file('sha384', 'composer-setup.php') === '55ce33d7678c5a611085589f1f3ddf8b3c52d662cd01d4ba75c0ee0459970c2200a51f492d557530c71c15d8dba01eae') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"

# download and install the 2.2.17 version
php composer-setup.php --version=2.2.17
```

Then use composer to install all the package. if no app/config/parameters.yml exist it will ask you some parameters
```shell
php composer.phar install --no-dev
```

