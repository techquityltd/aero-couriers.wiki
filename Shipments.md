# Shipments 

### Processing
The initial processing of a fulfillment creates a shipment, until the shipment has been committed this shipment can be modified allowing you to merge other fulfillments into it or even change the service the shipment will use. While the shipment is in a processing state the carrier will be unaware of any shipment, this is the case until you have committed the shipment.

### Committing
Committing is us sending the shipment to the carrier, once a shipment is committed you can no long make modifications and a label will be returned.

### Collecting
When a courier has collected a shipment you should mark the shipment as collected, this can be done in a few ways, the quickest one would be using the collection tool bar see [[Shipment Process]], here you can simply select a carrier and all outstanding shipments for that carrier will be marked as collected. The second way would be to mark an individual shipment as collected, this can be done via the fulfillment page, thirdly you can use the bulk action from the shipments manager screen marking specific shipments as collected. In a future release it would be good to have print manifest for collections, this will give the client a printout of shipments collected allowing the courier to sign for the shipments.

### Deleting
Deleting a shipment is usually easy, however, some couriers prevent shipments to be deleted if they are in some cases older than a certain number of days and some couriers don't have the option to delete via API, in these cases the shipment will remain but a message will exists as to why it cannot be deleted.

### Merging
If you have multiple parcels for 1 shipment you would create multiple fulfillments for that order and then merge the shipments from the shipment manager screens bulk action. When fulfillments are merged they will become the same shipment but treat as individual parcels on that shipment. Not all couriers offer the ability to send multiple parcels, if this is the case the shipment will simply treat the multiple fulfillments as one box. Fulfillments from other orders may also be merged proving the addresses match, this allows you to send two orders together if they are for the same customer.