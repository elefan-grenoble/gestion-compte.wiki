# Development environment installation on Windows (WIP)

## XAMP (Apache, PHP and MariaDB)

Download XAMMP on the [official website](https://sourceforge.net/projects/xampp/), The software still use PHP7, so one should download the las version of PHP7 (in February 2022, it is 7.4.27). Install it in ``C:\\XAMPP``. It can also be usfull to put ``C:\xampp\php`` in the windows ``PATH``

## Composer
Then one need composer, The last version of composer seem not working with Symfony 3.4. one way to install the wanted version is to downlead the script directly from the [web site]([https://getcomposer.org/download/](https://getcomposer.org/download/)). one can use  `php composer.phar self-update 2.2.17` to change the composer version.

```shell
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"

php -r "if (hash_file('sha384', 'composer-setup.php') === '55ce33d7678c5a611085589f1f3ddf8b3c52d662cd01d4ba75c0ee0459970c2200a51f492d557530c71c15d8dba01eae') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"

# download and install the 2.2.17 version
php composer-setup.php --version=2.2.17
```

Then use composer to install all the package. if no app/config/parameters.yml exist it will ask you some parameters:
```shell
php composer.phar install --no-dev
```
## MySQL first start

Start MySQL (1) and open the Shell (2) in XAMMP

![XAMP_MySQL_first_start](https://user-images.githubusercontent.com/31699829/209396471-90410736-b120-485a-9485-c963e6ec5f3d.png)

Then create the database (``secret`` the password):

```shell
mysql -uroot -psecret -e "DROP DATABASE IF EXISTS symfony;"
mysql -uroot -psecret -e "CREATE DATABASE IF NOT EXISTS symfony;"
mysql -uroot -psecret symfony < backup.sql
```

you may want to add a command at the top of your database dump to avoid cast issues with UT8: 
```SQL
SET NAMES utf8mb4;
```
## PHP configuration and php.ini

### UTF-8 compatibility

To avoid problems with the UTF-8 one has to change several settings in ``php.ini`` found in ``C:\xampp\php``.

```ini
default_charset = "utf-8"
mbstring.internal_encoding=utf-8
mbstring.http_output=UTF-8
mbstring.encoding_translation=On
mbstring.func_overload=2 
```