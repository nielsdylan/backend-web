## ejecutar primero la creacionde los esquemas en la base de datos -- ejecutar solo la pagina web  
    CREATE SCHEMA paginaweb;

# migracion de la pagina web 
    php artisan migrate:refresh --path=database/migrations/paginaWeb
# Procede a ejecutar el seeder de hotel
    php artisan db:seed --class='Database\Seeders\paginaweb\IndexSeeder'
