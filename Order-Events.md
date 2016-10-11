Here's an example of the tree of liquid drops available to you for the order events (see below).

_Note_: This tree is an illustrative, but not exhaustive - in theory, it goes on forever! - demonstration of the amount and structure of the data available to you.

_Warning_: The tree of liquid drops you encounter in practice will almost certainly be different than this. This is merely an example.

```
order
├── billing_address
├── customer
│   ├── customer_address
│   └── customer_default_address
├── discount
├── fulfillment
│   ├── fulfillment_event
│   └── fulfillment_line_item
│       └── line_item
│           ├── product
│           │   ├── custom_collection
│           │   ├── image
│           │   ├── image
│           │   └── product_option
│           └── variant
│               └── image
├── fulfillment
│   └── fulfillment_line_item
│       └── line_item
│           ├── product
│           │   ├── custom_collection
│           │   ├── image
│           │   ├── image
│           │   └── product_option
│           └── variant
│               └── image
├── fulfillment
│   └── fulfillment_line_item
│       └── line_item
│           ├── product
│           │   ├── custom_collection
│           │   ├── image
│           │   ├── image
│           │   ├── product_option
│           │   └── product_option
│           └── variant
│               └── image
├── fulfillment_event
├── line_item
│   ├── product
│   │   ├── custom_collection
│   │   ├── image
│   │   ├── product_option
│   │   └── product_option
│   └── variant
│       ├── image
├── tax_line
├── transaction
│   ├── payment_details
│   └── receipt
├── transaction
│   └── receipt
├── shipping_address
├── shipping_method
└── shop
    └── custom_collection
```

The tree is representative of what you can expect for the following events:
* an order is created
* an order is updated
* an order is paid
* an order is cancelled
* an order is fulfilled
* an order is partially_fulfilled

The remaining order event has limited data availability because Shopify deletes the data immediately, before ifshop has access to it:
* an order is deleted