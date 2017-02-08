The **Fulfillment** event class contains the following events:
* a fulfillment is created
* a fulfillment is updated

The `fulfillment` drop is the top-level drop that's defined for this class. Below is an example of the tree of liquid drops available to you.

**Example Usage:** To access the first collection title of the first line item in the first fulfillment of the order, you would use `fulfillment.fulfillment_line_items[0].line_item.product.collections[0].title`.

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
│           │   ├── product_option
│           │   └── product_option
│           └── variant
│               └── image
├── line_item
│   ├── product
│   │   ├── collection
│   │   ├── image
│   │   ├── product_option
│   │   └── product_option
│   └── variant
│       └── image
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
* a fulfillment is created
* a fulfillment is updated

_Note: This tree is an illustrative, but not exhaustive - in theory, it goes on forever! - demonstration of the assemblage and structure of the data available to you._

_Warning: The tree of liquid drops you encounter in practice will almost certainly have different dimensions than this. This is merely an example to show structure._