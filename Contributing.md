## Requirements

To start contributing with this project, the requirements are:

- [ ] PHP 7.4
- [ ] Composer 2.0

## Setup

Initialize a new Laravel 8 application in your machine.

```bash
larevel new pipes-development # or composer create-project --prefer-dist laravel/laravel pipes-development
```

Clone this repository into the root of your new application

```bash
# on <your-project>
git clone git@github.com:pipes-dev/pipes.git
```

Checkout to develop branch on the pipes folder and install composer dependencies

```bash
# on <your-project>/pipes
git checkout develop
composer install
```
Add the namespace of the project in your composer.json file and then generate a new autoload file

```json
# on composer.json
    "autoload": {
        "psr-4": {
            "App\\": "app/",
            "Database\\Factories\\": "database/factories/",
            "Database\\Seeders\\": "database/seeders/",
            "Pipes\\": "pipes/src/"
        }
    },
```
```bash
#on <your-project>
composer dump-autoload
```

Add the package service provider into your config/app.php in providers key

```php
# on <your-project/config/app.php
...
"providers" => [
        ...
        Pipes\PipesServiceProvider::class,
        ...
]
...
```

If you followed all the steps above, now you can start develop and contribuiting with this project.
