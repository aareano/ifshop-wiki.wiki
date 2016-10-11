Here's an example of the liquid tree available to you for these events:
* a customer is created
* a customer is disabled
* a customer is enabled
* a customer is updated

_Note_: The tree is not exhautive (in theory, it goes on forever) but illustrative of the amount and structure of the data available to you.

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

The following event has limited data availability because Shopify deletes the data immediately, before ifshop has access to it:
* a customer is deleted