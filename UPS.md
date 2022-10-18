# UPS

### Introduction
UPS 


## Installation
Require the ups package (aero couriers will be added automatically)
```shell
composer require techquity/aero-ups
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
[Shipping Package RESTful Developer Guide.pdf](https://github.com/techquityltd/aero-couriers/files/9810799/Shipping.Package.RESTful.Developer.Guide.pdf)
