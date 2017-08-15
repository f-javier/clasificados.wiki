### Symfony Installer

`$sudo mkdir -p /usr/local/bin`

`$sudo curl -LsS https://symfony.com/installer -o /usr/local/bin/symfony`

`$sudo chmod a+x /usr/local/bin/symfony`

Para actualizarlo, usar: symfony self-update

### Symfony Project

`$symfony new my_project_name`

### Retoques para "Desarrollo"

Modificaciones en el fichero .htaccess

Cambiar app.php por app_dev.php (¡¡ATENCION!! Sólo en el ordenador personal, para desarrollo, NUNCA EN PRODUCCION).