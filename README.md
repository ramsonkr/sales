composer install --no-dev --optimize-autoloader

cp .env.example .env

php artisan key:generate

php artisan migrate --force

php artisan optimize:clear

chmod -R 775 storage
chmod -R 775 bootstrap/cache

php artisan optimize:clear
php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan optimize


appolo 9DxgKz_AB0oQVLwrS1dAsQ for users mC9oxdbalisHJeJEbzuFRA
api for cms lead
n8n Ish@27#Kr
