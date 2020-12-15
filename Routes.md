## Liste des routes de l'api DropBoite

La liste complète des routes disponibles est consultable sur le code dans le dossier **routes**

### Gestion de l'utilisateur

  * `/user/incription` : Ajoute un utilisateur en lisant les informations suivantes : 
    * _username_* : nom d'utilisateur du nouveau compte
    * _email_* : email du nouvel utilisateur (voir syntaxe)
    * _password_* : mot de passe de l'utilisateur (doit respecter certains critères de syntaxe et sera crypté avant d'être stocké)

  * `/user/connexion` : Connecte un utilisateur avec en lisant les infos fournis : 
    * _email_*
    * _password_*







_*information obligatoire_