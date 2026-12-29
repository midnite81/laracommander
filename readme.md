# LaraCommander

[![Latest Stable Version](https://poser.pugx.org/midnite81/laracommander/version)](https://packagist.org/packages/midnite81/laracommander) [![Total Downloads](https://poser.pugx.org/midnite81/laracommander/downloads)](https://packagist.org/packages/midnite81/laracommander) [![Licence](https://poser.pugx.org/midnite81/laracommander/license.svg)](https://packagist.org/packages/midnite81/laracommander)

Run Laravel Artisan commands from a web dashboard, supply arguments and options, and read command output in the browser.

## Before you install

**Keep the dashboard private.** The default `/console` routes use only the `web` middleware. Anyone with access to the dashboard can potentially run Artisan commands. Configure authentication and administrator authorisation before making the routes reachable.

## Installation

Install the package in a Laravel application with an Artisan console kernel.

```bash
composer require "midnite81/laracommander:^2.0"
```

Laravel package discovery registers `Midnite81\LaraCommander\CommandServiceProvider`. If discovery is disabled, register this provider manually. Publish the [configuration](config/laracommander.php) with the following command.

```bash
php artisan vendor:publish --provider="Midnite81\LaraCommander\CommandServiceProvider"
```

## Configure access

In `config/laracommander.php`, update the existing entries. The example assumes your application defines a `run-artisan` ability for trusted administrators.

```php
'prefix' => 'admin/console',
'middleware' => ['web', 'auth', 'can:run-artisan'],
```

- Set `class` to the console kernel your application resolves. The default is `App\Console\Kernel::class`. If your application has no such class, use `Illuminate\Contracts\Console\Kernel::class` with Laravel's kernel binding.
- Review `accepted-namespaces`, `showable` and `hidden` to choose which commands appear. These settings filter the listing. Enforce access through route middleware.
- Check the dashboard, command details and execution routes with `php artisan route:list --path=admin/console -v`. Verify that guests and non-administrators cannot access them.

Once access is restricted, open `/admin/console` and follow the [dashboard guide](dashboard.md). Commands without arguments or options can run as soon as their command page is requested.

## Upgrading from 1.x

Version 2 uses a native POST form with Laravel's CSRF field. It no longer installs LaravelCollective HTML or registers the `Form` alias. Check custom views and other application code for dependencies on those helpers before upgrading. Keep any configuration you have already published.

Contributors running the development tools need PHP 8.3 or later for PHPUnit 12.
