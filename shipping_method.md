This drop is corresponds to [Shopify's](https://help.shopify.com/themes/liquid/objects/shipping_method).

#### missing properties
_none_

#### additional properties
_none_

***

* [shipping_method.handle](https://github.com/aareano/ifshop-wiki/wiki/shipping_method#shipping_methodhandle)
* [shipping_method.price](https://github.com/aareano/ifshop-wiki/wiki/shipping_method#shipping_methodprice)
* [shipping_method.title](https://github.com/aareano/ifshop-wiki/wiki/shipping_method#shipping_methodtitle)

***

#### shipping_method.handle

Returns the handle of the shipping method. The price of the shipping rate is appended to the end of the handle.

_Input_
```html
{{ shipping_method.handle }}
```

_Output_
```html
shopify-international-shipping-25.00
```

***

#### shipping_method.price

Returns the price of the shipping method. Use a money filter to return the value in a monetary format.

_Input_
```html
{{ shipping_method.price | money }}
```

_Output_
```html
$15
```

***

#### shipping_method.title

Returns the title of the shipping method.

_Input_
```html
{{ shipping_method.title }}
```

_Output_
```html
International Shipping
```
