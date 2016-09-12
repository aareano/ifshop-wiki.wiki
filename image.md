This drop is corresponds to [Shopify's](https://help.shopify.com/themes/liquid/objects/image).

#### missing properties
* image.position

#### additional properties
_none_

***

* [image.alt](https://github.com/aareano/ifshop-wiki/wiki/image#imagealt)
* [image.attached_to_variant?](https://github.com/aareano/ifshop-wiki/wiki/image#imageattached_to_variant)
* [image.id](https://github.com/aareano/ifshop-wiki/wiki/image#imageid)
* [image.product_id](https://github.com/aareano/ifshop-wiki/wiki/image#imageproduct_id)
* [image.src](https://github.com/aareano/ifshop-wiki/wiki/image#imagesrc)
* [image.variants](https://github.com/aareano/ifshop-wiki/wiki/image#imagevariants)


***

#### `image.alt`

Returns the alt tag of the image, set in the Products page of the Admin.


***

#### `image.attached_to_variant?`

Returns `true` if the image has been associated with a variant. Returns `false` otherwise. This can be used in cases where you want to create a gallery of images that are not associated with variants.


***

#### `image.id`

Returns the id of the image.


***

#### `image.product_id`

Returns the id of the image's product.


***

#### `image.position`

Returns the position of the image, starting at 1. This is the same as outputting forloop.index.


***

#### `image.src`

Returns the relative path of the product image. This is the same as outputting {{ image }}.

_Input_
```html
{% for image in product.images %}
    {{ image.src  }}
    {{ image }}
{% endfor %}
```

_Output_
```html
products/my_image.jpg
products/my_image.jpg
```

***

#### `image.variants`

Returns the variant object(s) that the image is associated with.

_Input_
```html
{% for image in product.images %}
    {% for variant in image.variants %}
        {{ image.src }} - used for the variant: {{ variant.title }}
    {% endfor %}
{% endfor %}
```

_Output_
```html
products/red-shirt.jpeg - used for the variant: Red
products/green-shirt.jpg - used for the variant: Green
products/yellow-shirt.jpg - used for the variant: Yellow
```
