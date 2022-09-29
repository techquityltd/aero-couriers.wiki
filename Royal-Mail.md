# Royal Mail

## Installation
Require the ups package (aero couriers will be added automatically)
```shell
composer require techquity/aero-royal-mail
```

Run the migrations (only required when first courier is installed)
```shell
php artisan migrate
```
## Optional Setup

Each Royal Mail service can have additional setup, this is configured as an additional attribute on the fulfillment method.

<img width="1219" alt="Screenshot 2022-09-29 at 09 39 53" src="https://user-images.githubusercontent.com/70376781/192983774-fc610963-52d9-4136-a0c4-e9c291ec9389.png">


Available:
* package_type
* send_notifications_to
* service_register_code
* consequential_loss
* receive_email_notification
* receive_sms_notification
* guaranteed_saturday_delivery
* request_signature_upon_delivery
* is_local_collect
* is_delivery_duty_paid

## Setup
1. [[Connectors]]
2. [[Services]]
3. [[Fulfillment Methods]]
4. [[Shipments]]

