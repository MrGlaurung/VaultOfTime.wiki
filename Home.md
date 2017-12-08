Welcome to the VaultOfTime wiki!

Setup of version 4 PHP Symphony:

composer create-project symfony/skeleton VaultOfTime
cd VaultOfTime

composer require server --dev
composer require sec-checker
composer require annotations
composer require --dev profiler
composer require twig
composer install

git init
git add .
git commit -m "Initial commit"

