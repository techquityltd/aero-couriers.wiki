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

Create a folder - dpd-labels - under storage/app on both the live and dev sites.

## Setup
1. [[Connectors]]
2. [[Services]]
3. [[Fulfillment Methods]]
4. [[Shipments]]

## API Docs
[DPD API Integration Specification v3.2.pdf](https://github.com/techquityltd/aero-couriers/files/9810912/DPD.API.Integration.Specification.v3.2.pdf)

[DPD Service Codes List APRIL 2020.pdf](https://github.com/techquityltd/aero-couriers/files/9810917/DPD.Service.Codes.List.APRIL.2020.pdf)

