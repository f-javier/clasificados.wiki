### Crear el proyecto Clasificados

`$mkdir dev`

`$cd dev`

`$symfony new clasificados`

### Permisos de Lectura/Escritura en

`$chmod 777 var/cache`

`$chmod 777 var/logs`

`$chmod 777 var/sessions`

### Descargar el proyecto desde GitHub

`$cd dev/clasificados`

`$git init`

`$git remote add github https://github.com/f-javier/clasificados.git`

`$git fetch github`

`$git reset --hard github/master`