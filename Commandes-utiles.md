## Créer un utilisateur non-membre

Exemple ci-dessous pour un compte non-membre admin. Mot de passe à réinitialiser lors de la première connexion.

```
INSERT INTO fos_user (username, username_canonical, email, email_canonical, enabled, password, roles) VALUES ('prenom', 'prenom', 'prenom.nom@example.com', 'prenom.nom@example.com', 1, 'password', 'a:1:{i:0;s:10:"ROLE_ADMIN";}');
```