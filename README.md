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


appolo Lq0DMLcLNLy5G93ZEoqbNg
api for cms lead
n8n Ish@27#Kr

Your user ID: 6b2b6f638122400010fbf210
Your team (workspace) ID: 6b2b6f638122400010fbf0bf
Account email: rameshcode96@gmail.com
