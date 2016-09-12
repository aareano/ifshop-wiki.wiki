This drop is corresponds to [Shopify's](https://help.shopify.com/themes/liquid/objects/shop).

#### additional properties
* `shop.collections`
* `shop.email_accent_color`
* `shop.email_logo_url`
* `shop.email_logo_width`
* `shop.shop`

#### missing properties
_none_

***

* [shop.address](https://github.com/aareano/ifshop-wiki/wiki/shop#shopaddress)
* [shop.collections](https://github.com/aareano/ifshop-wiki/wiki/shop#shopcollections)
* [shop.collections_count](https://github.com/aareano/ifshop-wiki/wiki/shop#shopcollections_count)
* [shop.currency](https://github.com/aareano/ifshop-wiki/wiki/shop#shopcurrency)
* [shop.description](https://github.com/aareano/ifshop-wiki/wiki/shop#shopdescription)
* [shop.domain](https://github.com/aareano/ifshop-wiki/wiki/shop#shopdomain)
* [shop.email](https://github.com/aareano/ifshop-wiki/wiki/shop#shopemail)
* [shop.email_accent_color](https://github.com/aareano/ifshop-wiki/wiki/shop#shopemail_accent_color)
* [shop.email_logo_url](https://github.com/aareano/ifshop-wiki/wiki/shop#shopemail_logo_url)
* [shop.email_logo_width](https://github.com/aareano/ifshop-wiki/wiki/shop#shopemail_logo_width)
* [shop.enabled_payment_types](https://github.com/aareano/ifshop-wiki/wiki/shop#shopenabled_payment_types)
* [shop.locale](https://github.com/aareano/ifshop-wiki/wiki/shop#shoplocale)
* [shop.metafields](https://github.com/aareano/ifshop-wiki/wiki/shop#shopmetafields)
* [shop.money_format](https://github.com/aareano/ifshop-wiki/wiki/shop#shopmoney_format)
* [shop.money_with_currency_format](https://github.com/aareano/ifshop-wiki/wiki/shop#shopmoney_with_currency_format)
* [shop.name](https://github.com/aareano/ifshop-wiki/wiki/shop#shopname)
* [shop.password_message](https://github.com/aareano/ifshop-wiki/wiki/shop#shoppassword_message)
* [shop.permanent_domain](https://github.com/aareano/ifshop-wiki/wiki/shop#shoppermanent_domain)
* [shop.products_count](https://github.com/aareano/ifshop-wiki/wiki/shop#shopproducts_count)
* [shop.secure_url](https://github.com/aareano/ifshop-wiki/wiki/shop#shopsecure_url)
* [shop.shop](https://github.com/aareano/ifshop-wiki/wiki/shop#shopshop)
* [shop.types](https://github.com/aareano/ifshop-wiki/wiki/shop#shoptypes)
* [shop.url](https://github.com/aareano/ifshop-wiki/wiki/shop#shopurl)
* [shop.vendors](https://github.com/aareano/ifshop-wiki/wiki/shop#shopvendors)

***

#### `shop.address`

Retuns the address drop for the shop.

***

#### `shop.collections`

Returns the collections in the shop.

***

#### `shop.collections_count`

Returns the number of collections in the shop.

***

#### `shop.currency`

Returns the shop's currency in three-letter format (ex: USD).

***

#### `shop.description`

Returns the description of the shop.

***

#### `shop.domain`

Returns the primary domain of the shop.

***

#### `shop.email`

Returns the shop's email address.

***

#### `shop.enabled_payment_types`

Returns an array of accepted credit cards for the shop. Use the payment_type_img_url filter to link to the SVG image file of the credit card.

The available values for this array are:

* `visa`
* `master`
* `american_express`
* `paypal`
* `jcb`
* `diners_club`
* `maestro`
* `discover`
* `dankort`
* `forbrugsforeningen`
* `dwolla`
* `bitcoin`
* `dodgecoin`
* `litecoin`

***

#### `shop.metafields`

Returns the shop's metafields. Metafields can only be set using the Shopify API .

***

#### `shop.money_format`

Returns a string that is used by Shopify to format money without showing the currency.

***

#### `shop.money_with_currency_format`

Returns a string that is used by Shopify to format money while also displaying the currency.

***

#### `shop.name`

Returns the shop's name.

***

#### `shop.password_message`

Returns the shop's password page message.

***

#### `shop.permanent_domain`

Returns the .myshopify.com URL of the shop.

***

#### `shop.products_count`

Returns the number of products in the shop.

***

#### `shop.shop`

Defined for the following events:
* your shop is updated

Returns the shop drop.

This property may seem a bit redundant, but it allows for consistent access to the global shop liquid variables. With this here, you can _always_ access those variables via `shop.property_name_here`, like `shop.email_logo_url`.

***

#### `shop.types`

Returns an array of all unique product types in the shop.

```html
{% for product_type in shop.types %}
  {{ product_type | link_to_type }}
{% endfor %}
```

***

#### `shop.url`

Returns the full URL of the shop.

_Input_
```html
{{ shop.url }}
```

_Output_
```html
http://johns-apparel.com
```

***

#### `shop.secure_url`

Returns the full URL of the shop prepended by the https protocol.

_Input_
```html
{{ shop.secure_url }}
```

_Output_
```html
https://johns-apparel.com
```

***

#### `shop.vendors`

Returns an array of all unique vendors in the shop.

{% for product_vendor in shop.vendors %}
  {{ product_vendor | link_to_vendor }}
{% endfor %}
***

#### `shop.locale`

Returns the locale that the shop is currently displayed in (ex: en, fr, pt-BR). See the documentation on theme translations for more details on this feature.

