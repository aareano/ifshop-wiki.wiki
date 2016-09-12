This drop **corresponds** to [Shopify's](https://help.shopify.com/themes/liquid/objects/cart)

#### additional properties
* `checkout.customer`
* `checkout.shop`
* `checkout.transaction`

#### missing properties
* `checkout.attributes`

***

## Properties

* [checkout.applied_gift_cards](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkoutapplied_gift_cards)
* [checkout.billing_address](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkoutbilling_address)
* [checkout.buyer_accepts_marketing](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkoutbuyer_accepts_marketing)
* [checkout.customer](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkoutcustomer)
* [checkout.discounts](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkoutdiscounts)
* [checkout.discounts_amount](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkoutdiscounts_amount)
* [checkout.discounts_savings](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkoutdiscounts_savings)
* [checkout.email](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkoutemail)
* [checkout.gift_cards_amount](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkoutgift_cards_amount)
* [checkout.id](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkoutid)
* [checkout.line_items](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkoutline_items)
* [checkout.name](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkoutname)
* [checkout.note](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkoutnote)
* [checkout.order](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkoutorder)
* [checkout.order_id](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkoutorder_id)
* [checkout.order_name](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkoutorder_name)
* [checkout.order_number](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkoutorder_number)
* [checkout.requires_shipping](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkoutrequires_shipping)
* [checkout.shipping_address](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkoutshipping_address)
* [checkout.shipping_method](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkoutshipping_method)
* [checkout.shipping_methods](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkoutshipping_methods)
* [checkout.shipping_price](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkoutshipping_price)
* [checkout.shop](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkoutshop)
* [checkout.subtotal_price](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkoutsubtotal_price)
* [checkout.tax_lines](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkouttax_lines)
* [checkout.tax_price](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkouttax_price)
* [checkout.total_price](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkouttotal_price)
* [checkout.transaction](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkouttransaction)
* [checkout.transactions](https://github.com/aareano/ifshop-wiki/wiki/checkout/#checkouttransactions)

***

#### `checkout.applied_gift_cards`

Returns the gift cards applied to the checkout.

***

#### `checkout.attributes`

Returns the attributes of the checkout, that were captured in the cart.

***

#### `checkout.billing_address`

Returns the billing address of the checkout.

***

#### `checkout.buyer_accepts_marketing`

Returns whether the buyer accepted the newsletter during the checkout.

_Input_
```html
{% if checkout.buyer_accepts_marketing %}
Thank you for subscribing to our newsletter. You will receive our exclusive newsletter deals!
{% endif %}
```

_Output_
```html
Thank you for subscribing to our newsletter. You will receive our exclusive newsletter deals!
```

***

#### `checkout.customer`

Returns the customer to whom the checkout belongs.

***

#### `checkout.discounts`

Returns the discounts applied to the checkout.

_Input_
```html
{% for discount in checkout.discounts %}
* {{ discount.code }}: {{ discount.amount | money }}
{% endfor %}
```

_Output_
```html
* secret-discount: $12.00
```

***

#### `checkout.discounts_amount`

Returns the sum of the amount of the discounts applied to the checkout. Use one of the money filters to return the value in a monetary format.

_Input_
```html
You save: {{ checkout.discounts_amount | money }} <br>
```

_Output_
```html
You save: $12.00
```

***

#### `checkout.discounts_savings`

Returns the sum of the savings of the discounts applied to the checkout. The negative opposite of discounts_amount. Use one of the money filters to return the value in a monetary format.

***

#### `checkout.email`

Returns the email used during the checkout.

***

#### `checkout.gift_cards_amount`

Returns the amount paid in gift cards of the checkout. Use one of the money filters to return the value in a monetary format.

***

#### `checkout.id`

Returns the id of the checkout.

***

#### `checkout.line_items`

Returns all the line items of the checkout.

***

#### `checkout.name`

Returns the name of the checkout. This value is identical to checkout.id with a hash prepended to it.

***

#### `checkout.note`

Returns the note of the checkout.

***

#### `checkout.order`

Returns the order created by the checkout. Depending on the payment gateway, the order might not have been created yet on the checkout order status page and this property could be nil.

***

#### `checkout.order_id`

Returns the id of the order created by the checkout. Depending on the payment gateway, the order might not have been created yet on the checkout order status page.

***

#### `checkout.order_name`

Returns the name of the order created by the checkout. Depending on the payment gateway, the order might not have been created yet on the checkout order status page.

***

#### `checkout.order_number`

Returns the number of the order created by the checkout. Depending on the payment gateway, the order might not have been created yet on the checkout order status page.

***

#### `checkout.requires_shipping`

Returns whether the checkout as a whole requires shipping, that is whether any of the line items require shipping.

_Input_
```html
{% if checkout.requires_shipping %}
You will receive an email with your shipment tracking number as soon as your order is shipped.
{% endif %}
```

_Output_
```html
You will receive an email with your shipment tracking number as soon as your order is shipped.
```

***

#### `checkout.shipping_address`

Returns the shipping address of the checkout.

***

#### `checkout.shipping_method`

Returns the shipping method of the checkout.

***

#### `checkout.shipping_methods`

Returns an array of shipping methods of the checkout.

_Input_
```html
Shipping methods: <br>
{% for shipping_method in checkout.shipping_methods %}
* {{ shipping_method.title }}: {{ shipping_method.price | money }} <br>
{% endfor %}
```

_Output_
```html
Shipping methods: <br>
* International Shipping: $12.00
```

***

#### `checkout.shipping_price`

Returns the shipping price of the checkout. Use one of the money filters to return the value in a monetary format.

***

#### `checkout.shop`

Defined for the following events:
* a checkout is created
* a checkout is deleted
* a checkout is updated

Returns the shop drop.

***

#### `checkout.subtotal_price`

Returns the sum of the the cart's line-item prices after any line-item discount or cart discount has been deducted. The subtotal doesn't include taxes (unless taxes are included in the prices) or shipping costs.

_Input_
```
<!-- subtotal = total dollar value of cart items - line-item discount  - cart discount -->
Subtotal: {{ checkout.subtotal_price | money }}
```

_Output_
```html
<!-- for a cart containing a $500 product with a $50 cart discount -->
Subtotal: $450.00
```

***

#### `checkout.tax_lines`

Returns all the tax lines of the checkout.

***

#### `checkout.tax_price`

Returns the tax price of the checkout, whether the taxes are included or not in the prices. Use one of the money filters to return the value in a monetary format.

***

#### `checkout.total_price`

Returns the total price of the checkout. Use one of the money filters to return the value in a monetary format.

_Input_
```
<!-- Total = subtotal + shipping cost - shipping discount + taxes -->
Total: {{ checkout.total_price | money }}
```

_Output_
```html
<!-- For a $500 product with a $50 discount, $10 shipping, and a tax rate of 20% -->
Total: $552.00
```

***

#### `checkout.transactions`

Returns an array of transactions from the checkout.