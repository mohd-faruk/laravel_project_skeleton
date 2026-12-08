# Laravel Application

A Laravel 13 application using Blade and Vite+ for frontend assets. PHP code is
checked with PHPStan, and the project uses Pest for tests and type coverage.

## Requirements

- PHP 8.3 or later
- Composer 2
- Node.js 24 or later with npm
- Xdebug for the coverage test suite

## Setup

Clone the repository and enter the project directory:

```bash
git clone https://github.com/mohd-faruk/repo.git
cd repo
```

Install the dependencies and initialize the application:

```bash
composer setup
```

This installs PHP and npm dependencies, creates the local environment file,
generates the application key, runs database migrations, and builds frontend
assets.

Start the local development services with:

```bash
composer dev
```

## Tests and quality checks

Run the full test and quality suite:

```bash
composer test
```

Run individual checks when needed:

```bash
composer test:types
composer test:type-coverage
composer test:unit
composer test:lint
```

To install browsers for browser tests:

```bash
npx playwright install
```

## Maintenance

Update PHP and npm dependency requirements with:

```bash
composer update:requirements
```
