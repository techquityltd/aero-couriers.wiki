# Royal Mail

## Installation
Require the Royal Mail package (aero couriers will be added automatically)
```shell
composer require techquity/aero-royal-mail
```

Run the migrations (only required when first courier is installed)
```shell
php artisan migrate
```

If using a database queue connection you will need to add a new worker called ``couriers``

Create a folder - royal_mail-labels - under storage/app on both the live and dev sites.

## Optional Setup

Each Royal Mail service can have additional setup, this is configured as an additional attribute on the fulfillment method.

<img width="1219" alt="Screenshot 2022-09-29 at 09 39 53" src="https://user-images.githubusercontent.com/70376781/192983774-fc610963-52d9-4136-a0c4-e9c291ec9389.png">


**Available:**
* ``package_type`` - default: undefined. letter largeLetter smallParcel mediumParcel parcel documents
* ``send_notifications_to`` sender recipient billing
* ``service_register_code`` string <= 2 characters
* ``consequential_loss`` integer <int32> [ 0 .. 10000 ]
* ``receive_email_notification`` boolean
* ``receive_sms_notification`` boolean
* ``guaranteed_saturday_delivery`` boolean
* ``request_signature_upon_delivery`` boolean
* ``is_local_collect`` boolean
* ``is_delivery_duty_paid`` boolean

## Setup
1. [[Connectors]]
2. [[Services]]
3. [[Fulfillment Methods]]
4. [[Shipments]]

## API Docs
[REST Docs](https://api.parcel.royalmail.com/#operation/)
[Client Login](https://auth.parcel.royalmail.com/account/login)
