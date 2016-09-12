This drop is corresponds to [Shopify's](https://help.shopify.com/themes/liquid/objects/discount).

#### missing properties
_none_

#### additional properties
_none_

***

* [discount.amount](https://github.com/aareano/ifshop-wiki/wiki/discount#discountamount)
* [discount.code](https://github.com/aareano/ifshop-wiki/wiki/discount#discountcode)
* [discount.id](https://github.com/aareano/ifshop-wiki/wiki/discount#discountid)
* [discount.savings](https://github.com/aareano/ifshop-wiki/wiki/discount#discountsavings)
* [discount.title](https://github.com/aareano/ifshop-wiki/wiki/discount#discounttitle)
* [discount.total_amount](https://github.com/aareano/ifshop-wiki/wiki/discount#discounttotal_amount)
* [discount.total_savings](https://github.com/aareano/ifshop-wiki/wiki/discount#discounttotal_savings)
* [discount.type](https://github.com/aareano/ifshop-wiki/wiki/discount#discounttype)

***

#### `discount.id`

Returns the id of the discount.

***

#### `discount.title`

Returns the title or discount code of the discount.

_Input_
```html
{{ discount.title }}
```

_Output_
```html
SPRING14
```

***

#### `discount.code`

Returns the title or discount code of the discount. Same as discount.title.

***

#### `discount.amount`

Returns the amount of the discount. Use one of the money filters to return the value in a monetary format.

_Input_
```html
{{ discount.amount | money }}
```

_Output_
```html
$25
```

***

#### `discount.total_amount`

Returns the total amount of the discount if it has been applied to multiple line items. Use a money filter to return the value in a monetary format.

***

#### `discount.savings`

Returns the amount of the discount's savings. The negative opposite of amount. Use one of the money filters to return the value in a monetary format.

_Input_
```html
{{ discount.savings | money }}
```

_Output_
```html
$-25
```

***

#### `discount.total_savings`

Returns the total amount of the discount's savings if it has been applied to multiple line items. The negative opposite of total_amount. Use a money filter to return the value in a monetary format.

***

#### `discount.type`

Returns the type of the discount. The possible values of `discount.type` are:

* `FixedAmountDiscount`
* `PercentageDiscount`
* `ShippingDiscount`