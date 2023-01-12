# Parcelforce

### Introduction
Parcelforce are unable to provide a REST API so this integration will provide the client with a CSV to batch import to Parcelforce.

This package will require Laravel Excel.

## Installation
Require the ups package (aero couriers will be added automatically)
```shell
composer require techquity/aero-parcelforce
```

Run the migrations (only required when first courier is installed)
```shell
php artisan migrate
```

If using a database queue connection you will need to add a new worker called ``couriers``

## Setup
1. [[Connectors]]
2. [[Services]]
3. [[Fulfillment Methods]]
4. [[Shipments]]

## API Docs
[Import Spec](https://www.parcelforce.net/import_spec.htm)
[Laravel Exel](https://docs.laravel-excel.com/)

