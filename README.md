composer install --no-dev --optimize-autoloader

cp .env.example .env

php artisan key:generate

php artisan migrate --force

php artisan optimize:clear
