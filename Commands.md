## Pipes.dev available commands

### Application level command

#### Install

Initialize pipes.dev in the main laravel application, creating the packages folder in the root.

```bash
php artisan pipes:install app
```

### Packages

#### Create

Creates a new package into packages folder. The <package-name> param must be in pascal case. Eg.: Auth, Ecommerce, Marketplace

```bash
php artisan pipes:make package <PackageName>
```
#### Remove

Remove a package from packages folder.

```bash
php artisan pipes:remove package <PackageName>
```

### Models

#### Create

Creates a new model into a package.

```bash
php artisan pipes:make model <ModelName> --package=<PackageName>
```

### Actions

#### Create

Creates a new action into a package.

```bash
php artisan pipes:make action <ActionName> --package=<PackageName>
```

#### List

List all actions registered in the pipes package

```bash
php artisan pipes:list action --filter=<string-to-search>(optional)
```

### Controllers

#### Create

Creates a new controller into a package.

```bash
php artisan pipes:make controller <ControllerName> --package=<PackageName>
```
