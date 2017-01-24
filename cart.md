This drop **corresponds** to [Shopify's](https://help.shopify.com/themes/liquid/objects/cart)

#### missing properties
* `checkout.attributes`

#### additional properties
* `checkout.shop`

***

* [cart.item_count](https://github.com/aareano/ifshop-wiki/wiki/cart/#cartitem_count)
* [cart.items](https://github.com/aareano/ifshop-wiki/wiki/cart/#cartitems)
* [cart.note](https://github.com/aareano/ifshop-wiki/wiki/cart/#cartnote)
* [cart.shop](https://github.com/aareano/ifshop-wiki/wiki/cart/#cartshop)
* [cart.total_price](https://github.com/aareano/ifshop-wiki/wiki/cart/#carttotal_price)
* [cart.total_weight](https://github.com/aareano/ifshop-wiki/wiki/cart/#carttotal_weight)

***

#### `cart.item_count`

Returns the number of items inside the cart.

_Input_
```
{{ cart.item_count }} {{ cart.item_count | pluralize: 'Item', 'Items' }} ({{ cart.total_price | money }})
```

_Output_
```
25 Items ($53.00)
```

***

#### `cart.items`

Returns all of the line items in the cart.

***

#### `cart.note`

The note on the cart.

_Input_
```
{{ note }}
```

_Output_
```
Hope you like the gift, Kylea!
```

***

#### `cart.shop`

Defined for the following events:
* a cart is created
* a cart is updated

Returns the shop drop.

***

#### `cart.total_price`

Returns the total price of all of the items in the cart.

***

#### `cart.total_weight`

Returns the total weight of all of the items in the cart in grams.
