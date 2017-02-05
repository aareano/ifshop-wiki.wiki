The **Order** event class contains the following events:
* an order is created
* an order is updated
* an order is paid
* an order is cancelled
* an order is fulfilled
* an order is partially_fulfilled
* an order is deleted

The `order` drop is the top-level drop that's defined for this class. Below is an example of the tree of liquid drops available to you.

**Example Usage:** To access the provice (or state) of the default address of the customer to whom the order belongs, you would use `order.customer.default_address.provice`.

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
│           │   ├── collection
│           │   ├── image
│           │   ├── image
│           │   └── product_option
│           └── variant
│               └── image
├── fulfillment
│   └── fulfillment_line_item
│       └── line_item
│           ├── product
│           │   ├── collection
│           │   ├── image
│           │   ├── image
│           │   └── product_option
│           └── variant
│               └── image
├── fulfillment
│   └── fulfillment_line_item
│       └── line_item
│           ├── product
│           │   ├── collection
│           │   ├── image
│           │   ├── image
│           │   ├── product_option
│           │   └── product_option
│           └── variant
│               └── image
├── fulfillment_event
├── line_item
│   ├── product
│   │   ├── collection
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
    └── collection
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

_Note: This tree is an illustrative, but not exhaustive - in theory, it goes on forever! - demonstration of the assemblage and structure of the data available to you._

_Warning: The tree of liquid drops you encounter in practice will almost certainly have different dimensions than this. This is merely an example to show structure._