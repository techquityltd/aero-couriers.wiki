# Creating a new courier.

All the reusable logic has been extracted and sits in the aero-couriers module, so all that should be required is the mapping of the shipments.

To get started quickly you should clone the [Template Package](https://github.com/techquityltd/aero-courier-template).

You will need to replace the composer.json data with the correct courier data, you should also change the namespaces in the composer.json along with each class.


## [Services](https://github.com/techquityltd/aero-courier-template/blob/main/src/ExampleServices.php)
This is where you should define the list of services, this can be setup manually or in some cases the courier may provide an API endpoint in which you would fetch all services. They need to be mapped as show in the example.

## [Service Provider](https://github.com/techquityltd/aero-courier-template/blob/main/src/ExampleServiceProvider.php)
Each courier service provider needs to add the couriers driver to the relation morph, this allows the driver to be selected from a fulfilment driver. You should also configure any required settings from here.

## [Driver](https://github.com/techquityltd/aero-courier-template/blob/main/src/ExampleDriver.php)
The driver is the what control how the package responds to a courier request. 

## [Client / Request](https://github.com/techquityltd/aero-courier-template/blob/main/src/Client/Request.php)
This is where you will authenticate the guzzle client and then pass the request off to the response using a proxy call method.

## [Client / Response](https://github.com/techquityltd/aero-courier-template/blob/main/src/Client/Response.php)
The response is to map data from the couriers response and return back the required fields such as tracking numbers of labels.


If in doubt take a look at the couriers already built.