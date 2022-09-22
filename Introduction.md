# Introduction

Aero Couriers is a module built to make it easier to implement new courier integrations. It adds the infrastructure to process shipments in bulk and easily manage them throughout the shipment process. Before Aero Couriers all our fulfilment integrations where handled differently which resulted in a really inconsistent and troublesome environment when using multiple couriers together, this module brings them all together reusing the core functionality.

Each courier comes as its own package and automatically includes the courier module, this allows us to only install the required couriers for the client. 