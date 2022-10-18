# FedEx

## Installation
Require the FedEx package (aero couriers will be added automatically)
```shell
composer require techquity/aero-fedex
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
[Docs](https://developer.fedex.com/api/en-us/catalog/ship/v1/docs.html#operation/Create%20Shipment)
Username and Password for docs in keeper.
