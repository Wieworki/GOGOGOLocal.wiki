Para levantar el servidor de laravel: 

1) Recordar que se deben instalar los paquetes especificados en el archivo "composer.json":

En Windows: posicionarse en la carpeta de "Back server" desde la consola, CD "Back server", y ejecutar el comando "composer install", el cual creará la carpeta "vendor".

2) En caso de que la base de datos aún no haya sido creada, correr el comando "php artisan migrate".
Si es necesario actualizar la base de datos desde los archivos de migración, correr "php artisan migrate:refresh"

3) El comando para levantar el servidor es "php artisan serve"
