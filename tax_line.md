This drop is corresponds to [Shopify's](https://help.shopify.com/themes/liquid/objects/tax_line).

#### additional properties
_none_

#### missing properties
_none_

***

* [tax_line.title](https://github.com/aareano/ifshop-wiki/wiki/tax_line#tax_linetitle)
* [tax_line.price](https://github.com/aareano/ifshop-wiki/wiki/tax_line#tax_lineprice)
* [tax_line.rate](https://github.com/aareano/ifshop-wiki/wiki/tax_line#tax_linerate)
* [tax_line.rate_percentage](https://github.com/aareano/ifshop-wiki/wiki/tax_line#tax_linerate_percentage)

***

#### tax_line.title

Returns the title of the tax.

_Input_
```html
{{ tax_line.title }}
```

_Output_
```html
GST
```

***

#### tax_line.price

Returns the amount of the tax. Use one of the money filters to return the value in a monetary format.

_Input_
```html
{{ tax_line.price | money }}
```

_Output_
```html
€25
```

***

#### tax_line.rate

Returns the rate of the tax in decimal notation.

_Input_
```html
 {{ tax_line.rate }}
 ```

_Output_
```html
0.14
```

***

#### tax_line.rate_percentage

Returns the rate of the tax in percentage format.

_Input_
```html
{{ tax_line.rate_percentage }}%
```

_Output_
```html
14%
```
