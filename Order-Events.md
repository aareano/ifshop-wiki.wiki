Here's an example of the tree of liquid drops available to you for the order events (see below).

_Note_: This tree is an illustrative, but not exhaustive - in theory, it goes on forever! - demonstration of the amount and structure of the data available to you.

_Warning_: The tree of liquid drops you encounter in practice will almost certainly be different than this. This is merely an example.

```
order
├── billingAddress
├── customer
│   ├── customerAddress
│   └── customerDefaultAddress
├── discount
├── fulfillment
│   ├── fulfillmentEvent
│   ├── fulfillmentLineItem
│   │   ├── lineItem
│   │   │   ├── product
│   │   │   │   ├── customCollection
│   │   │   │   ├── image
│   │   │   │   ├── image
│   │   │   │   └── productOption
│   │   │   └── variant
│   │   │       └── image
├── fulfillment
│   ├── fulfillmentLineItem
│   │   ├── lineItem
│   │   │   ├── product
│   │   │   │   ├── customCollection
│   │   │   │   ├── image
│   │   │   │   ├── image
│   │   │   │   └── productOption
│   │   │   └── variant
│   │   │       └── image
├── fulfillment
│   ├── fulfillmentLineItem
│   │   ├── lineItem
│   │   │   ├── product
│   │   │   │   ├── customCollection
│   │   │   │   ├── image
│   │   │   │   ├── productOption
│   │   │   │   └── productOption
│   │   │   └── variant
│   │   │       └── image
├── fulfillmentEvent
├── lineItem
│   ├── product
│   │   ├── customCollection
│   │   ├── image
│   │   ├── productOption
│   │   └── productOption
│   └── variant
│       ├── image
├── taxLine
├── transaction
│   ├── paymentDetails
│   └── receipt
├── transaction
│   └── receipt
├── shippingAddress
├── shippingMethod
└── shop
    └── customCollection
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