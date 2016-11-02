This action is available for all event classes.

This action acts as a filter for an action sequence. Add filters to this action just as you would to any other action, the difference is that instead of just moving on to the next action if the filters don't all pass, the ifshop will stop moving down action sequence and no more actions will be executed. If all of the filters do pass, the ifshop will proceed down the action sequence as normal.

This effectively allows you to consolidate conditions that you would otherwise need to apply to every action individually.

## Custom Conditions

This is a super cool feature. I'm glad you're here. Let's get started.

### Part 1. Do you know how to use liquid?

* No? Then get excited, because your shop is about to become extensibly flexible. Begin [here](https://help.shopify.com/themes/liquid).
* Yes? Awesome, move on to part two.

### Part 2: Examples

Take a look at the examples below - mold them to fit your purpose, or send me a question with the in-app chat feature.

* [an item product title equals](https://github.com/aareano/ifshop-wiki/wiki/Continue-%28a.k.a.-Filter%29#an-item-product-title-equals)
* [an item product title contains](https://github.com/aareano/ifshop-wiki/wiki/Continue-%28a.k.a.-Filter%29#an-item-product-title-contains)
* [an item vendor name equals](https://github.com/aareano/ifshop-wiki/wiki/Continue-%28a.k.a.-Filter%29#an-item-vendor-name-equals)
* [an item vendor name contains](https://github.com/aareano/ifshop-wiki/wiki/Continue-%28a.k.a.-Filter%29#an-item-vendor-name-contains)
* [an item price equals](https://github.com/aareano/ifshop-wiki/wiki/Continue-%28a.k.a.-Filter%29#an-item-price-equals)
* [an item price is greater than](https://github.com/aareano/ifshop-wiki/wiki/Continue-%28a.k.a.-Filter%29#an-item-price-is-greater-than)
* [an item quantity equals](https://github.com/aareano/ifshop-wiki/wiki/Continue-%28a.k.a.-Filter%29#an-item-quantity-equals)
* [an item quantity is greater than](https://github.com/aareano/ifshop-wiki/wiki/Continue-%28a.k.a.-Filter%29#an-item-quantity-is-greater-than)
* [all item product titles equal](https://github.com/aareano/ifshop-wiki/wiki/Continue-%28a.k.a.-Filter%29#all-item-product-titles-equal)
* [the total price equals](https://github.com/aareano/ifshop-wiki/wiki/Continue-%28a.k.a.-Filter%29#the-total-price-equals)
* [the total price is greater than](https://github.com/aareano/ifshop-wiki/wiki/Continue-%28a.k.a.-Filter%29#the-total-price-is-greater-than)
* [the product tags contain all of these tags (case sensitive)](https://github.com/aareano/ifshop-wiki/wiki/Continue-%28a.k.a.-Filter%29#the-product-tags-contain-all-of-these-tags-case-sensitive)
* [the product tags contain any of these tags (case sensitive)](https://github.com/aareano/ifshop-wiki/wiki/Continue-%28a.k.a.-Filter%29#the-product-tags-contain-any-of-these-tags-case-sensitive)
* [the title equals](https://github.com/aareano/ifshop-wiki/wiki/Continue-%28a.k.a.-Filter%29#the-title-equals)
* [the title contains](https://github.com/aareano/ifshop-wiki/wiki/Continue-%28a.k.a.-Filter%29#the-title-contains)

#### an item product title equals

This filter iterates through an array of `line_item`s, checking to see if any product title _is equal to_ the value of `my_title`.

_prelude_
```
{% assign my_title = "Sample Title" | downcase %}

{% for item in line_items %}

  {% assign product_title = item.product.title | downcase %}

  {% if product_title == my_title %}
    {% assign result = true %}
  {% else %}
    {% assign result = false %}
  {% endif %}

  {% if result or results %}
    {% assign results = true %}
  {% else %}
    {% assign results = false %}
  {% endif %}

{% else %}

  {% assign results = true %}

{% endfor %}
```

_condition_
```
results
```

#### an item product title contains

This filter iterates through an array of `line_item`s, checking to see if any product title _contains_ the value of `my_title`.

_prelude_
```
{% assign my_title = "Sample Title" | downcase %}

{% for item in line_items %}

  {% assign product_title = item.product.title | downcase %}

  {% if product_title contains my_title %}
    {% assign result = true %}
  {% else %}
    {% assign result = false %}
  {% endif %}

  {% if result or results %}
    {% assign results = true %}
  {% else %}
    {% assign results = false %}
  {% endif %}

{% else %}

  {% assign results = true %}

{% endfor %}
```

_condition_
```
results
```

#### an item vendor name equals

This filter iterates through an array of `line_item`s, checking to see if any product title _is equal to_ the value of `my_title`.

_prelude_
```
{% assign my_vendor = "Sample Vendor" | downcase %}

{% for item in line_items %}

  {% assign product_vendor = item.product.vendor | downcase %}

  {% if product_vendor == my_vendor %}
    {% assign result = true %}
  {% else %}
    {% assign result = false %}
  {% endif %}

  {% if result or results %}
    {% assign results = true %}
  {% else %}
    {% assign results = false %}
  {% endif %}

{% else %}

  {% assign results = true %}

{% endfor %}
```

_condition_
```
results
```

#### an item vendor name contains

This filter iterates through an array of `line_item`s, checking to see if any product title _contains_ the value of `my_title`.

_prelude_
```
{% assign my_vendor = "Sample Vendor" | downcase %}

{% for item in line_items %}

  {% assign product_vendor = item.product.vendor | downcase %}

  {% if product_vendor contains my_vendor %}
    {% assign result = true %}
  {% else %}
    {% assign result = false %}
  {% endif %}

  {% if result or results %}
    {% assign results = true %}
  {% else %}
    {% assign results = false %}
  {% endif %}

{% else %}

  {% assign results = true %}

{% endfor %}
```

_condition_
```
results
```

#### an item price equals

This filter iterates through an array of `line_item`s, checking to see if any variant price _is equal to_ the value of `my_price`.

Note that a price of `10000` is the amount in cents, and so will be interpreted as $100.00. Prices will always be divided by 100 to get the dollar value.

_prelude_
```
{% assign my_price = 10000 | money_without_currency | times: 1 %}

{% for item in line_items %}

  {% assign variant_price = item.variant.price | money_without_currency | times: 1 %}

  {% if variant_price == my_price %}
    {% assign result = true %}
  {% else %}
    {% assign result = false %}
  {% endif %}

  {% if result or results %}
    {% assign results = true %}
  {% else %}
    {% assign results = false %}
  {% endif %}

{% else %}

  {% assign results = true %}

{% endfor %}
```

_condition_
```
results
```

#### an item price is greater than

This filter iterates through an array of `line_item`s, checking to see if any variant price _is greater than_ the value of `my_price`.

Note that a price of `10000` is the amount in cents, and so will be interpreted as $100.00. Prices will always be divided by 100 to get the dollar value.

_prelude_
```
{% assign my_price = 10000 | money_without_currency | times: 1 %}

{% for item in line_items %}

  {% assign variant_price = item.variant.price | money_without_currency | times: 1 %}

  {% if variant_price > my_price %}
    {% assign result = true %}
  {% else %}
    {% assign result = false %}
  {% endif %}

  {% if result or results %}
    {% assign results = true %}
  {% else %}
    {% assign results = false %}
  {% endif %}

{% else %}

  {% assign results = true %}

{% endfor %}
```

_condition_
```
results
```

#### an item quantity equals

This filter iterates through an array of `line_item`s, checking to see if any line item quantity _is equal to_ the value of `my_quantity`.

_prelude_
```
{% assign my_quantity = "5" | times: 1 %}

{% for item in line_items %}

  {% assign variant_quantity = item.quantity | times: 1 %}

  {% if variant_quantity == my_quantity %}
    {% assign result = true %}
  {% else %}
    {% assign result = false %}
  {% endif %}

  {% if result or results %}
    {% assign results = true %}
  {% else %}
    {% assign results = false %}
  {% endif %}

{% else %}

  {% assign results = true %}

{% endfor %}
```

_condition_
```
results
```

#### an item quantity is greater than

This filter iterates through an array of `line_item`s, checking to see if any line item quantity _is greater than_ the value of `my_quantity`.

_prelude_
```
{% assign my_quantity = "5" | times: 1 %}

{% for item in line_items %}

  {% assign variant_quantity = item.quantity | times: 1 %}

  {% if variant_quantity > my_quantity %}
    {% assign result = true %}
  {% else %}
    {% assign result = false %}
  {% endif %}

  {% if result or results %}
    {% assign results = true %}
  {% else %}
    {% assign results = false %}
  {% endif %}

{% else %}

  {% assign results = true %}

{% endfor %}
```

_condition_
```
results
```

#### all item product titles equal

This filter iterates through an array of `line_item`s, checking to see if all product titles _are equal to_ the value of `my_title`.

_prelude_
```
{% assign my_title = "Sample Title" | downcase %}

{% assign results = true %}

{% for item in line_items %}

  {% assign product_title = item.product.title | downcase %}

  {% if product_title == my_title %}
    {% assign result = true %}
  {% else %}
    {% assign result = false %}
  {% endif %}

  {% if result and results %}
    {% assign results = true %}
  {% else %}
    {% assign results = false %}
  {% endif %}

{% else %}

  {% assign results = true %}

{% endfor %}
```

_condition_
```
results
```

#### the total price equals

This filter checks to see if the total price of an order _is equal to_ the value of `my_price`.

Note that a price of `10000` is the amount in cents, and so will be interpreted as $100.00. Prices will always be divided by 100.

_prelude_
```
{% assign my_price = 10000 | money_without_currency %}
{% assign my_price = my_price | times: 1 %}

{% assign total_price = total_price | money_without_currency %}
{% assign total_price = total_price | times: 1 %}
```

_condition_
```
total_price == my_price
```
 
#### the total price is greater than

This filter checks to see if the total price of an order _is greater than_ the value of `my_price`.

Note that a price of `10000` is the amount in cents, and so will be interpreted as $100.00. Prices will always be divided by 100.

_prelude_
```
{% assign my_price = 10000 | money_without_currency %}
{% assign my_price = my_price | times: 1 %}

{% assign total_price = total_price | money_without_currency %}
{% assign total_price = total_price | times: 1 %}
```

_condition_
```
total_price > my_price
```

#### the product tags contain all of these tags (case sensitive)

This filter iterates through a array of tags (strings), checking to see if all of the tags held in `my_tags` are present.

_prelude_
```
{% assign my_tags = "comma-separated, tags" | split: ', ' %}

{% assign results = true %}

{% for tag in my_tags %}

  {% assign tag = ', ' | append: tag | append: ', ' %}

  {% if product.tags contains tag %}
    {% assign result = true %}
  {% else %}
    {% assign result = false %}
  {% endif %}

  {% if result and results %}
    {% assign results = true %}
  {% else %}
    {% assign results = false %}
  {% endif %}

{% else %}

  {% assign results = true %}

{% endfor %}
```

_condition_
```
results
```
 
#### the product tags contain any of these tags (case sensitive)

This filter iterates through a array of tags (strings), checking to see if any of the tags held in `my_tags` are present.

_prelude_
```
{% assign my_tags = "comma-separated, tags" | split: ', ' %}

{% for tag in my_tags %}

  {% assign tag = ', ' | append: tag | append: ', '%}

  {% if product.tags contains tag %}
    {% assign result = true %}
  {% else %}
    {% assign result = false %}
  {% endif %}

  {% if result or results %}
    {% assign results = true %}
  {% else %}
    {% assign results = false %}
  {% endif %}

{% else %}

  {% assign results = true %}

{% endfor %}
```

_condition_
```
results
```

#### the title equals

This filter checks to see if the title of a product _is equal to_ the value of `my_title`.

_prelude_
```
{% assign my_title = "Sample Title" %}

{% assign title = title | downcase %}
{% assign my_title = my_title | downcase %}
```

_condition_
```
title == my_title
```

#### the title contains

This filter checks to see if the title of a product _contains_ the value of `my_title`.

_prelude_
```
{% assign my_title = "Sample Title" %}

{% assign exposed_title = title | downcase %}
{% assign my_title = my_title | downcase %}
```

_condition_
```
exposed_title contains my_title
```