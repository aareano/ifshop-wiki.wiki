This drop is corresponds to [Shopify's](https://help.shopify.com/themes/liquid/objects/variant).

#### additional properties
_none_

#### missing properties
* `variant.next_incoming_date`
* `variant.selected`

***

* [variant.available](https://github.com/aareano/ifshop-wiki/wiki/variant#variantavailable)
* [variant.barcode](https://github.com/aareano/ifshop-wiki/wiki/variant#variantbarcode)
* [variant.compare_at_price](https://github.com/aareano/ifshop-wiki/wiki/variant#variantcompare_at_price)
* [variant.id](https://github.com/aareano/ifshop-wiki/wiki/variant#variantid)
* [variant.image](https://github.com/aareano/ifshop-wiki/wiki/variant#variantimage)
* [variant.incoming](https://github.com/aareano/ifshop-wiki/wiki/variant#variantincoming)
* [variant.inventory_management](https://github.com/aareano/ifshop-wiki/wiki/variant#variantinventory_management)
* [variant.inventory_policy](https://github.com/aareano/ifshop-wiki/wiki/variant#variantinventory_policy)
* [variant.inventory_quantity](https://github.com/aareano/ifshop-wiki/wiki/variant#variantinventory_quantity)
* [variant.next_incoming_date](https://github.com/aareano/ifshop-wiki/wiki/variant#variantnext_incoming_date)
* [variant.option1](https://github.com/aareano/ifshop-wiki/wiki/variant#variantoption1)
* [variant.option2](https://github.com/aareano/ifshop-wiki/wiki/variant#variantoption2)
* [variant.option3](https://github.com/aareano/ifshop-wiki/wiki/variant#variantoption3)
* [variant.price](https://github.com/aareano/ifshop-wiki/wiki/variant#variantprice)
* [variant.requires_shipping](https://github.com/aareano/ifshop-wiki/wiki/variant#variantrequires_shipping)
* [variant.selected](https://github.com/aareano/ifshop-wiki/wiki/variant#variantselected)
* [variant.sku](https://github.com/aareano/ifshop-wiki/wiki/variant#variantsku)
* [variant.taxable](https://github.com/aareano/ifshop-wiki/wiki/variant#varianttaxable)
* [variant.title](https://github.com/aareano/ifshop-wiki/wiki/variant#varianttitle)
* [variant.url](https://github.com/aareano/ifshop-wiki/wiki/variant#varianturl)
* [variant.weight](https://github.com/aareano/ifshop-wiki/wiki/variant#variantweight)
* [variant.weight_in_unit](https://github.com/aareano/ifshop-wiki/wiki/variant#variantweight_in_unit)
* [variant.weight_unit](https://github.com/aareano/ifshop-wiki/wiki/variant#variantweight_unit)

***

#### `variant.available`

Returns `true` if the variant is available for purchase, or `false` if it not. For a variant to be available, its `variant.inventory_quantity` must be greater than zero or `variant.inventory_policy` must be set to continue. A variant with no `variant.inventory_management` is also considered available.

***

#### `variant.barcode`

Returns the variant's barcode.

***

#### `variant.compare_at_price`

Returns the variant's compare at price. Use a money filter to return the value in a monetary format.

***

#### `variant.id`

Returns the variant's unique ID.

***

#### `variant.image`

Returns the image object associated with the variant.

_Input_
```html
{{ variant.image.src }}
```

_Output_
```html
products/red-shirt.jpeg
```

***

#### `variant.incoming`

Returns `true` if the variant has incoming inventory.

***

#### `variant.inventory_management`

Returns the variant's inventory tracking service.

***

#### `variant.inventory_policy`

Returns the string continue if the "Allow users to purchase this item, even if it is no longer in stock." checkbox is checked in the variant options in the Admin. Returns deny if it is unchecked.

***

#### `variant.inventory_quantity`

Returns the variant's inventory quantity.

***

#### `variant.option1`

Returns the value of the variant's first option.

***

#### `variant.option2`

Returns the value of the variant's second option.

***

#### `variant.option3`

Returns the value of the variant's third option.

***

#### `variant.price`

Returns the variant's price. Use a money filter to return the value in a monetary format.

***

#### `variant.requires_shipping`

Returns `true` if the variant is set to require shipping, or `false` if it does not.

***

#### `variant.sku`

Returns the variant's SKU.

***

#### `variant.taxable`

Returns `true` if taxes are charged for the variant, or `false` if they are not.

***

#### `variant.title`

Returns the concatenation of all the variant's option values, joined by / characters.

_Input_
```html
<!-- If variant's option1, option2, and option3 are "Red", "Small", "Wool", respectively -->
{{ variant.title }}
```

_Output_
```html
Red / Small / Wool
```

***

#### `variant.url`

Returns a URL that is unique to only one product variant. The variant ID is used as the unique identifier.

_Input_
```html
{{ variant.url }}
```

_Output_
```html
http://my-store.myshopify.com/products/t-shirt?variant=12345678
```

***

#### `variant.weight`

Returns the variant's weight in grams. Use the weight_with_unit filter to convert it to your store's weight format or the weight unit configured on the variant.

***

#### `variant.weight_unit`

Returns the unit for the weight configured on the variant. Works well paired with the weight_in_unit attribute and the weight_with_unit filter.

***

#### `variant.weight_in_unit`

Returns the weight of the product converted to the unit configured on the variant. Works well paired with the weight_unit attribute and the weight_with_unit filter.

