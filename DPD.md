# DPD

## Installation
Require the DPD package (aero couriers will be added automatically)
```shell
composer require techquity/aero-dpd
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

