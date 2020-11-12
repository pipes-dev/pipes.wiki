## Pipes.dev available commands

### Application level command

#### Install

Initialize pipes.dev in the main laravel application, creating the packages folder in the root.

```bash
php artisan pipes:install
```

### Packages command

#### Create

Creates a new package into packages folder. The <package-name> param must be in pascal case. Eg.: Auth, Ecommerce, Marketplace

```bash
php artisan pipes:package create <package-name>
```