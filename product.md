This drop is corresponds to [Shopify's](https://help.shopify.com/themes/liquid/objects/product).

#### additional properties
* `product.shop`
* `product.published_at`
* `product.published_scope`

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

A * indicates the field is modifiable.

* [`product.available`](https://github.com/aareano/ifshop-wiki/wiki/product#productavailable)
* [`product.collections`](https://github.com/aareano/ifshop-wiki/wiki/product#productcollections)
* [`product.compare_at_price_max`](https://github.com/aareano/ifshop-wiki/wiki/product#productcompare_at_price_max)
* [`product.compare_at_price_min`](https://github.com/aareano/ifshop-wiki/wiki/product#productcompare_at_price_min)
* [`product.compare_at_price_varies`](https://github.com/aareano/ifshop-wiki/wiki/product#productcompare_at_price_varies)
* [`product.content`](https://github.com/aareano/ifshop-wiki/wiki/product#productcontent)
* [`product.description`](https://github.com/aareano/ifshop-wiki/wiki/product#productdescription)
* [`product.featured_image`](https://github.com/aareano/ifshop-wiki/wiki/product#productfeatured_image)
* [`product.first_available_variant`](https://github.com/aareano/ifshop-wiki/wiki/product#productfirst_available_variant)
* [`product.handle`](https://github.com/aareano/ifshop-wiki/wiki/product#producthandle)
* [`product.id`](https://github.com/aareano/ifshop-wiki/wiki/product#productid)
* [`product.image`](https://github.com/aareano/ifshop-wiki/wiki/product#productimage)
* [`product.images`](https://github.com/aareano/ifshop-wiki/wiki/product#productimages)
* [`product.options`](https://github.com/aareano/ifshop-wiki/wiki/product#productoptions)
* [`product.price`](https://github.com/aareano/ifshop-wiki/wiki/product#productprice)
* [`product.price_max`](https://github.com/aareano/ifshop-wiki/wiki/product#productprice_max)
* [`product.price_min`](https://github.com/aareano/ifshop-wiki/wiki/product#productprice_min)
* [`product.price_varies`](https://github.com/aareano/ifshop-wiki/wiki/product#productprice_varies)
* [`product.published_at`*](https://github.com/aareano/ifshop-wiki/wiki/product#productpublished_at)
* [`product.published_scope`](https://github.com/aareano/ifshop-wiki/wiki/product#productpublished_scope)
* [`product.shop`](https://github.com/aareano/ifshop-wiki/wiki/product#productshop)
* [`product.tags`](https://github.com/aareano/ifshop-wiki/wiki/product#producttags)
* [`product.template_suffix`](https://github.com/aareano/ifshop-wiki/wiki/product#producttemplate_suffix)
* [`product.title`](https://github.com/aareano/ifshop-wiki/wiki/product#producttitle)
* [`product.type`](https://github.com/aareano/ifshop-wiki/wiki/product#producttype)
* [`product.url`](https://github.com/aareano/ifshop-wiki/wiki/product#producturl)
* [`product.variants`](https://github.com/aareano/ifshop-wiki/wiki/product#productvariants)
* [`product.vendor`](https://github.com/aareano/ifshop-wiki/wiki/product#productvendor)

***

#### `product.available`

Returns `true` if a product is available for purchase. Returns `false` if all of the products variants' inventory_quantity values are zero or less, and their inventory_policy is not set to "Allow users to purchase this item, even if it is no longer in stock."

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

#### `product.compare_at_price_max`

Returns the highest compare at price. Use one of the money filters to return the value in a monetary format.

***

#### `product.compare_at_price_min`

Returns the lowest compare at price. Use one of the money filters to return the value in a monetary format.

***

#### `product.compare_at_price_varies`

Returns `true` if the compare_at_price_min is different from the compare_at_price_max. Returns `false` if they are the same.

***

#### `product.published_at`*

Returns the date of when this product was published.

**Update Instructions:**

Use the date filter with `"%F %R %z"`. Keep in mind this date will be evaluated in the UTC time zone, so adjust it as needed (use the date filters)..

_Input_
```html
{{ my_publishing_date | date: "%F %R %z" }}
```

_Output_
```html
"2017-01-23 20:56 -0500"
```

***

#### `product.published_scope`

Returns the sales channels in which the product is visible (e.g. "global").

***

#### `product.content`

Returns the description of the product. Alias for product.description.

***

#### `product.description`

Returns the description of the product.

***

#### `product.featured_image`

Returns the relative URL of the product's featured image.

***

#### `product.first_available_variant`

Returns the [variant](/themes/liquid/objects/variant/) object of the first product variant that is available for purchase. In order for a variant to be available, its variant.inventory_quantity must be greater than zero or variant.inventory_policy must be set to continue. A variant with no inventory_policy is considered available.

***

#### `product.handle`

Returns the handle of a product.

***

#### `product.id`

Returns the id of the product.

***

#### `product.images`

Returns an array of the product's images. Use the product_img_url filter to link to the product image on Shopify's Content Delivery Network.

_Input_
```html
{% for image in product.images %}
    <img src="{{ image.src | product_img_url: 'medium' }}">
{% endfor %}
```

_Output_
```html
<img src="//cdn.shopify.com/s/files/1/0087/0462/products/shirt14_medium.jpeg?v=1309278311" />
<img src="//cdn.shopify.com/s/files/1/0087/0462/products/nice_shirt_medium.jpeg?v=1331480777">
<img src="//cdn.shopify.com/s/files/1/0087/0462/products/aloha_shirt_medium.jpeg?v=1331481001">
```

***

#### `product.image`

The product.image object has the following attributes:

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

Returns the price of the product, or the price of the first variant. Use one of the money filters to return the value in a monetary format.

***

#### `product.price_max`

Returns the highest price of the product. Use one of the money filters to return the value in a monetary format.

***

#### `product.price_min`

Returns the lowest price of the product. Use one of the money filters to return the value in a monetary format.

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

#### `product.tags`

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

#### `product.title`

Returns the title of the product.

***

#### `product.type`

Returns the type of the product.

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

#### `product.vendor`

Returns the vendor of the product.
