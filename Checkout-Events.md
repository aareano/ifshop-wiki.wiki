Here's an example of the tree of liquid drops available to you for the checkout events (see below).

_Note_: This tree is an illustrative, but not exhaustive - in theory, it goes on forever! - demonstration of the amount and structure of the data available to you.

_Warning_: The tree of liquid drops you encounter in practice will almost certainly be different than this. This is merely an example.

```
checkout
├── customer
│   ├── customerAddress
│   └── customerDefaultAddress
├── lineItem
│   ├── product
│   │   ├── customCollection
│   │   ├── image
│   │   ├── image
│   │   └── productOption
│   └── variant
│       └── image
├── shippingAddress
├── shop
│   └── customCollection
└── shippingMethod
```

The tree is representative of what you can expect for the following events:
* a checkout is created
* a checkout is updated

The remaining checkout event has limited data availability because Shopify deletes the data immediately, before ifshop has access to it:
* a checkout is deleted