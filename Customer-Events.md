Here's an example of the tree of liquid drops available to you for the customer events (see below).

_Note_: This tree is an illustrative, but not exhaustive - in theory, it goes on forever! - demonstration of the amount and structure of the data available to you.

_Warning_: The tree of liquid drops you encounter in practice will almost certainly be different than this. This is merely an example.

```
customer
├── customerAddress
├── customerDefaultAddress
├── order
│   ├── billingAddress
│   ├── discount
│   ├── fulfillment
│   │   ├── fulfillmentLineItem
│   │   │   ├── lineItem
│   │   │   │   ├── product
│   │   │   │   │   ├── customCollection
│   │   │   │   │   ├── image
│   │   │   │   │   ├── image
│   │   │   │   │   ├── productOption
│   │   │   │   │   └── productOption
│   │   │   │   ├── variant
│   │   │   │   │   └── image
│   ├── fulfillment
│   │   ├── fulfillmentLineItem
│   │   │   ├── lineItem
│   │   │   │   ├── product
│   │   │   │   │   ├── customCollection
│   │   │   │   │   ├── image
│   │   │   │   │   ├── productOption
│   │   │   │   │   └── productOption
│   │   │   │   └── variant
│   │   │   │       └── image
│   ├── lineItem
│   │   ├── product
│   │   │   ├── customCollection
│   │   │   ├── image
│   │   │   ├── image
│   │   │   ├── image
│   │   │   ├── productOption
│   │   │   └── productOption
│   │   └── variant
│   │       └── image
│   ├── taxLine
│   ├── transaction
│   │   ├── paymentDetails
│   │   └── receipt
│   ├── transaction
│   │   └── receipt
│   ├── shippingAddress
│   └── shippingMethod
└── shop
    └── customCollection
```

The tree is representative of what you can expect for the following events:
* a customer is created
* a customer is disabled
* a customer is enabled
* a customer is updated

The remaining customer event has limited data availability because Shopify deletes the data immediately, before ifshop has access to it:
* a customer is deleted