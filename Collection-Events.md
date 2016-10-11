Here's an example of the tree of liquid drops available to you for the collection events (see below).

_Note_: This tree is an illustrative, but not exhaustive - in theory, it goes on forever! - demonstration of the amount and structure of the data available to you.

_Warning_: The tree of liquid drops you encounter in practice will almost certainly be different than this. This is merely an example.

```
customCollection
├── product
│   ├── image
│   ├── image
│   ├── image
│   ├── image
│   ├── image
│   ├── image
│   ├── productOption
│   ├── productOption
│   ├── variant
│   │   └── image
│   ├── variant
│   │   └── image
│   ├── variant
│   │   └── image
│   ├── variant
│   │   └── image
│   ├── variant
│   │   └── image
│   ├── variant
│   │   └── image
│   ├── variant
│   │   └── image
│   └── variant
│       └── image
├── product
│   ├── image
│   ├── image
│   ├── image
│   ├── image
│   ├── image
│   ├── productOption
│   ├── variant
│   │   └── image
│   ├── variant
│   │   └── image
│   └── variant
│       └── image
└── shop
```

The tree is representative of what you can expect for the following events:
* a collection is created
* a collection's product list changes

The remaining collection event has limited data availability because Shopify deletes the data immediately, before ifshop has access to it:
* a collection is deleted