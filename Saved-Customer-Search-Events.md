Here's an example of the tree of liquid drops available to you for the customer saved search events (see below).

_Note_: This tree is an illustrative, but not exhaustive - in theory, it goes on forever! - demonstration of the amount and structure of the data available to you.

_Warning_: The tree of liquid drops you encounter in practice will almost certainly be different than this. This is merely an example.

```
customer_group
├── customer
│   ├── customer_address
│   ├── customer_address
│   └── customer_default_address
├── customer
│   ├── customer_address
│   └── customer_default_address
├── customer
│   ├── customer_address
│   └── customer_default_address
├── customer
│   ├── customer_address
│   └── customer_default_address
└── shop
    └── custom_collection

```

The tree is representative of what you can expect for the following events:
* a customer saved search is created
* a customer saved search is updated

The remaining customer saved search event has limited data availability because Shopify deletes the data immediately, before ifshop has access to it:
* a customer saved search is deleted