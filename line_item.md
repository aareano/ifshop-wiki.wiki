This drop is corresponds to [Shopify's](https://help.shopify.com/themes/liquid/objects/line_item).

#### additional properties
* `line_item.fulfillable_quantity`
* `line_item.fulfillment_status`

#### missing properties
* `line_item.properties`
* `line_item.fulfillment`

#### missing [Shopify email properties](https://help.shopify.com/manual/sell-online/notifications/email-variables#line-item)
The following properties are available in Shopify's email templates, but are not (yet) available in ifshop's email templates.
* `line_item.applied_discounts` (POS and draft orders only)
* `line_item.custom` (Draft orders only)


***

* [line_item.discounts](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemdiscounts)
* [line_item.fulfillable_quantity](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemfulfillable_quantity)
* [line_item.fulfillment_service](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemfulfillment_service)
* [line_item.gift_card](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemgift_card)
* [line_item.grams](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemgrams)
* [line_item.id](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemid)
* [line_item.image](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemimage)
* [line_item.key](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemkey)
* [line_item.line_price](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemline_price)
* [line_item.message](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemmessage)
* [line_item.original_line_price](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemoriginal_line_price)
* [line_item.original_price](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemoriginal_price)
* [line_item.price](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemprice)
* [line_item.product](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemproduct)
* [line_item.product_id](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemproduct_id)
* [line_item.properties](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemproperties)
* [line_item.quantity](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemquantity)
* [line_item.requires_shipping](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemrequires_shipping)
* [line_item.sku](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemsku)
* [line_item.successfully_fulfilled_quantity](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemsuccessfully_fulfilled_quantity)
* [line_item.taxable](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemtaxable)
* [line_item.title](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemtitle)
* [line_item.total_discount](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemtotal_discount)
* [line_item.url](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemurl)
* [line_item.variant](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemvariant)
* [line_item.variant_id](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemvariant_id)
* [line_item.vendor](https://github.com/aareano/ifshop-wiki/wiki/line_item#line_itemvendor)


***

#### `line_item.discounts`

Returns any discounts that scripts have applied to the line item. Only has a value if you are using the Script Editor app.

***

#### `line_item.fulfillment`

Returns the fulfillment of the line item.

***

#### `line_item.fulfillable_quantity`

Returns the amount available to fulfill. This is the `quantity - max(refunded_quantity, fulfilled_quantity) - pending_fulfilled_quantity - open_fulfilled_quantity`.

***

#### `line_item.fulfillment_service`

Returns the fulfillment service associated with the line item's variant. Line items that have no fulfillment service will return manual.


***

#### `line_item.fulfillment_status`

Returns how far along an order is in terms line items fulfilled. Valid values are:

* `"fulfilled"`
* `"null"`
* `"partial"`


***

#### `line_item.gift_card`

Returns true if the line item's product is a gift card, or false if it is not.

***

#### `line_item.grams`

Returns the weight of the line item. Use the weight_with_unit filter to format the weight.

***

#### `line_item.image`

Returns the line item's image.

You can apply the img_url filter directly to the line item instead of its image attribute. This will generate a working image URL for any object with an image attribute (variant, product, line item, collection), image object, or image src. This is useful for line items, since it will output the item's variant image or the product's featured image if no variant image exists.

In the example, note that the output is the same no matter if img_url is used on line_item or line_item.image.

_Input_
```html
{{ line_item.image | img_url: 'small' | img_tag }}
{{ line_item | img_url: 'small' | img_tag }}
```

_Output_
```html
<img src="//cdn.shopify.com/s/files/1/0159/3350/products/hvt401_red_small.jpg?v=1398706734" />
<img src="//cdn.shopify.com/s/files/1/0159/3350/products/hvt401_red_small.jpg?v=1398706734" />
```

***

#### `line_item.key`

Returns the line item key, a unique identifier for the line item. The line item key is constructed from the line item's variant ID plus a hash of the line item's properties, even if the item has no additional properties.

_Input_
```html
{{ line_item.key }}
```

_Output_
```html
17285644550:70ff98a797ed385f6ef25e6e974708ca
```

***

#### `line_item.line_price`

Returns the combined price of all the items in the line_item. This is equal to `line_item.price` times `line_item.quantity`.

***

#### `line_item.message`

Returns the discount message if a script has applied a discount to the line item. Only has a value if you are using the Script Editor app.

***

#### `line_item.original_line_price`

Returns the original price of the line item before discounts were applied. Only has a value if you are using the Script Editor app.

***

#### `line_item.original_price`

Returns the original price of the line item before discounts were applied. Only has a value if you are using the Script Editor app.

***

#### `line_item.price`

Returns the price of the line item's variant.

***

#### `line_item.product`

Returns the product of the line item.

***

#### `line_item.product_id`

Returns the ID of the line item's product.

***

#### `line_item.quantity`

Returns the quantity of the line item.

***

#### `line_item.requires_shipping`

Returns true if the variant of the line item requires shipping, or false if it does not.

***

#### `line_item.sku`

Returns the SKU (stock keeping unit) of the line item's variant.

***

#### `line_item.successfully_fulfilled_quantity`

Returns the successfully fulfilled quantity of the line item.

***

#### `line_item.taxable`

Returns true if taxes are charged on the line item's variant, or false if they are not.

***

#### `line_item.title`

Returns the title of the line item. line_item.title combines both the line item's product.title and the line item's variant.title, separated by a hyphen.

_Input_
```html
{{ line_item.title }}
```

_Output_
```html
Balloon Shirt - Medium
```

To output just the product title or variant title, you can access the title of the respective variables.

_Input_
```html
Product title: {{ line_item.product.title }}
Variant title: {{ line_item.variant.title }}
```

_Output_
```html
Product title: Balloon Shirt
Variant title: Medium
```

***

#### `line_item.total_discount`

Returns the total amount of all discounts applied to the line item. Only has a value if you are using the Script Editor app.

***

#### `line_item.url`

Returns the relative URL of the line item's variant. The relative URL does not include your store's root URL (mystore.myshopify.com).

***

#### `line_item.variant`

Returns the variant of the line item.

***

#### `line_item.variant_id`

Returns the ID of the line item's variant.

***

#### `line_item.vendor`

Returns the vendor of the line item's product.

***

#### `line_item.id`

Returns the ID of the line item, which is the same as the variant ID of the line item.

