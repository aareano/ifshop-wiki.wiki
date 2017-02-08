This drop is corresponds to [Shopify's](https://help.shopify.com/themes/liquid/objects/product).

#### additional properties
* `product.body_html`
* `product.product_type`
* `product.publish_on`
* `product.published_at`
* `product.published_scope`
* `product.shop`

#### missing properties
* `product.selected_variant`
* `product.selected_or_first_available_variant`
* `product.collections`
* `product.compare_at_price_max`
* `product.compare_at_price_min`
* `product.compare_at_price_varies`

#### altered properties
* `product.options`

***

* [`product.available`](https://github.com/aareano/ifshop-wiki/wiki/product#productavailable)
* [`product.body_html`](https://github.com/aareano/ifshop-wiki/wiki/product#productbody_html)
* [`product.collections`](https://github.com/aareano/ifshop-wiki/wiki/product#productcollections)
* [`product.first_available_variant`](https://github.com/aareano/ifshop-wiki/wiki/product#productfirst_available_variant)
* [`product.handle`*](https://github.com/aareano/ifshop-wiki/wiki/product#producthandle)
* [`product.id`](https://github.com/aareano/ifshop-wiki/wiki/product#productid)
* [`product.image`](https://github.com/aareano/ifshop-wiki/wiki/product#productimage)
* [`product.images`](https://github.com/aareano/ifshop-wiki/wiki/product#productimages)
* [`product.options`](https://github.com/aareano/ifshop-wiki/wiki/product#productoptions)
* [`product.price`](https://github.com/aareano/ifshop-wiki/wiki/product#productprice)
* [`product.price_max`](https://github.com/aareano/ifshop-wiki/wiki/product#productprice_max)
* [`product.price_min`](https://github.com/aareano/ifshop-wiki/wiki/product#productprice_min)
* [`product.price_varies`](https://github.com/aareano/ifshop-wiki/wiki/product#productprice_varies)
* [`product.published_at`*](https://github.com/aareano/ifshop-wiki/wiki/product#productpublished_at)
* [`product.published_scope`*](https://github.com/aareano/ifshop-wiki/wiki/product#productpublished_scope)
* [`product.shop`](https://github.com/aareano/ifshop-wiki/wiki/product#productshop)
* [`product.tags`*](https://github.com/aareano/ifshop-wiki/wiki/product#producttags)
* [`product.template_suffix`](https://github.com/aareano/ifshop-wiki/wiki/product#producttemplate_suffix)
* [`product.title`*](https://github.com/aareano/ifshop-wiki/wiki/product#producttitle)
* [`product.product_type`*](https://github.com/aareano/ifshop-wiki/wiki/product#product_type)
* [`product.publish_on`*](https://github.com/aareano/ifshop-wiki/wiki/product#publish_on)
* [`product.url`](https://github.com/aareano/ifshop-wiki/wiki/product#producturl)
* [`product.variants`](https://github.com/aareano/ifshop-wiki/wiki/product#productvariants)
* [`product.vendor`*](https://github.com/aareano/ifshop-wiki/wiki/product#productvendor)

__*__ indicates the field can be updated.

***

#### `product.available`

Returns `true` if a product is available for purchase. Returns `false` if all of the products variants' inventory_quantity values are zero or less, and their inventory_policy is not set to "Allow users to purchase this item, even if it is no longer in stock."

***

#### `product.body_html`

Returns the (HTML) description of the product.

Alias: `product.content`
Alias: `product.description`

***

#### `product.collections`

Returns an array of all of the collections a product belongs to.

_Input_
```html
This product belongs in the following collections:

{% for collection in product.collections %}
    {{ collection.title }}
{% endfor %}
```

_Output_
```html
This product belongs in the following collections:

Sale
Shirts
Spring
```

***

#### `product.published_at`*

Returns the date of when this product was published.

**Update Instructions:**

Use the `iso8601` filter. Keep in mind this date will be evaluated in the UTC time zone, so adjust the date object you pass into `iso8601` as needed with the [other date filters](https://github.com/aareano/ifshop-wiki/wiki/Date-Filters).

To unpublish the product, set this field to `nil`.

_Input_
```html
{{ my_publishing_date | iso8601 }}
```

_Output_
```html
2017-02-03T01:47:10-05:00
```

***

#### `product.published_scope`*

Returns the sales channels in which the product is visible (e.g. "global").

**Update Instructions:**

This is a simple text field.

There may be limits on the scopes available - this is being clarified up with Shopify staff.

***

#### `product.first_available_variant`

Returns the [variant](/themes/liquid/objects/variant/) object of the first product variant that is available for purchase. In order for a variant to be available, its variant.inventory_quantity must be greater than zero or variant.inventory_policy must be set to continue. A variant with no inventory_policy is considered available.

***

#### `product.handle`*

Returns the handle of a product.

**Update Instructions:**

Remember a handle is lowercase with any spaces and special characters replaced by hyphens (-). [Here are some details](https://help.shopify.com/themes/customization/collections/special-characters-in-handles).

***

#### `product.id`

Returns the id of the product.

***

#### `product.image`

Returns the image associated with the product.

Alias: `product.featured_image`

***

#### `product.images`

Returns an array of the product's images.

***

#### `product.options`

Returns an array of the product's product_options.

_Input_
```html
{% for option in product.options %}
    {{ option.name }}
{% endfor %}
```

_Output_
```html
Color Size Material
```

Use size if you need to determine how many options a product has.

_Input_
```html
{{ product.options.size }}
```

_Output_
```html
3
```

***

#### `product.price`

Returns the price of the first variant. Use one of the money filters to return the value in a monetary format.

***

#### `product.price_max`

Returns the highest price of all the product's variants. Use one of the money filters to return the value in a monetary format.

***

#### `product.price_min`

Returns the lowest price of all the product's variants. Use one of the money filters to return the value in a monetary format.

***

#### `product.price_varies`

Returns `true` if the product's variants have varying prices. Returns `false` if all of the product's variants have the same price.

***

#### `product.shop`

Defined for the following events:
* a product is created
* a product is updated
* a product is deleted

Returns the shop drop.

***

#### `product.tags`*

Returns an array of all of the product's tags. The tags are returned in alphabetical order.

_Input_
```html
{% for tag in product.tags %}
    {{ tag }}
{% endfor %}
```

_Output_
```html
new
leather
sale
special
```

**Update Instructions:**

If you try to update this field with custom liquid code, it is an easy field to update incorrectly, which can cause a lot of havoc in your store if you use tags regulaly. It is highly recommended that you use the "add tags" and "remove tags" options on the [Modify a value](https://github.com/aareano/ifshop-wiki/wiki/Modify-A-Value) action to update this field.

Make extra sure to have comma-with-space separated tags for the add/remove tag options:

**Good:** `my, tags, are-awesome`

**Bad:** `my,  ,,  tags,are,awesome`

***

#### `product.template_suffix`

Returns the name of the custom product template assigned to the product, without the product. prefix nor the .liquid suffix. Returns nil if a custom template is not assigned to the product.

_Input_
```html
<!-- on product.wholesale.liquid -->
{{ product.template_suffix }}
```

_Output_
```html
wholesale
```

***

#### `product.title`*

Returns the title of the product.

**Update Instructions:**

None. This is a simple text field.

***

#### `product.product_type`*

Returns the type of the product.

Alias: `product.type`

**Update Instructions:**

None. This is a simple text field.

***

#### `product.publish_on`*

This is a **write-only** (cannot be read) attribute of the product, **it is only used for updates.** `product.publish_on` is used to move the publishing date into the future.

If a product is already published, setting this value in the future will not unpublish it. The recommended method is to set the `publish_on` value, then unpublish the product, in that order.

Note that if the product is unpublished, setting the `publish_on` date for the current time or a time in the past will publish the product, but it will take some time (around a minute) for the effect to take. I don't know why this is - the vagaries of Shopify's API.

**Update Instructions:**

Use the `iso8601` filter. Keep in mind this date will be evaluated in the UTC time zone, so adjust the date object you pass into `iso8601` as needed with the [other date filters](https://github.com/aareano/ifshop-wiki/wiki/Date-Filters).

To unpublish the product, set this field to `nil`.

_Input_
```html
{{ my_publishing_date | iso8601 }}
```

_Output_
```html
2017-02-03T01:47:10-05:00

***

#### `product.url`

Returns the relative URL of the product.

_Input_
```html
{{ product.url }}
```

_Output_
```html
/products/awesome-shoes
```

***

#### `product.variants`

Returns an array the product's variants.

***

#### `product.vendor`*

Returns the vendor of the product.

**Update Instructions:**

None. This is a simple text field.
