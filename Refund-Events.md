Here's an example of the tree of liquid drops available to you for the refund events (see below).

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
│   ├── fulfillmentLineItem
│   │   ├── lineItem
│   │   │   ├── product
│   │   │   │   ├── customCollection
│   │   │   │   ├── image
│   │   │   │   ├── image
│   │   │   │   ├── image
│   │   │   │   └── productOption
│   │   │   └── variant
│   │   │   │   └── image
│   ├── fulfillmentLineItem
│   │   ├── lineItem
│   │   │   ├── product
│   │   │   │   ├── customCollection
│   │   │   │   ├── image
│   │   │   │   ├── image
│   │   │   │   ├── image
│   │   │   │   ├── productOption
│   │   │   │   └── productOption
│   │   │   └── variant
│   │   │   │   └── image
├── lineItem
│   ├── product
│   │   ├── customCollection
│   │   ├── image
│   │   ├── image
│   │   ├── image
│   │   └── productOption
│   └── variant
│   │   └── image
├── lineItem
│   ├── product
│   │   ├── customCollection
│   │   ├── image
│   │   ├── image
│   │   ├── image
│   │   ├── productOption
│   │   └── productOption
│   └── variant
│       └── image
├── refund
│   ├── transaction
│   │   └── receipt
│   └── refundLineItem
│   │   └── lineItem
│   ├── refundLineItem
│       └── lineItem
├── refund
│   ├── transaction
│   │   └── receipt
│   ├── refundLineItem
│   │   └── lineItem
│   ├── refundLineItem
│       └── lineItem
├── transaction
│   ├── paymentDetails
│   └── receipt
├── transaction
│   └── receipt
├── transaction
│   └── receipt
├── shippingAddress
├── shippingMethod
└── shop
    └── customCollection

```

The tree is representative of what you can expect for the following events:
* an refund is created
