This drop is corresponds to [Shopify's](https://help.shopify.com/themes/liquid/objects/gift-card).

#### missing properties
_none_

#### additional properties
_none_

***

* [gift_card.balance](https://github.com/aareano/ifshop-wiki/wiki/gift_card#gift_cardbalance)
* [gift_card.code](https://github.com/aareano/ifshop-wiki/wiki/gift_card#gift_cardcode)
* [gift_card.currency](https://github.com/aareano/ifshop-wiki/wiki/gift_card#gift_cardcurrency)
* [gift_card.customer](https://github.com/aareano/ifshop-wiki/wiki/gift_card#gift_cardcustomer)
* [gift_card.enabled](https://github.com/aareano/ifshop-wiki/wiki/gift_card#gift_cardenabled)
* [gift_card.expired](https://github.com/aareano/ifshop-wiki/wiki/gift_card#gift_cardexpired)
* [gift_card.expires_on](https://github.com/aareano/ifshop-wiki/wiki/gift_card#gift_cardexpires_on)
* [gift_card.initial_value](https://github.com/aareano/ifshop-wiki/wiki/gift_card#gift_cardinitial_value)
* [gift_card.properties](https://github.com/aareano/ifshop-wiki/wiki/gift_card#gift_cardproperties)
* [gift_card.url](https://github.com/aareano/ifshop-wiki/wiki/gift_card#gift_cardurl)

***

#### `gift_card.balance`

Returns the amount of money remaining on the gift card.

***

#### `gift_card.code`

Returns the code that was used to redeem the gift card.

***

#### `gift_card.currency`

Returns the currency that the card was issued in.

***

#### `gift_card.customer`

Returns the customer variable of the customer that the gift card is assigned to.

_Input_
```html
Hey, {{ gift_card.customer.first_name }}!
```

_Output_
```html
Hey, John!
```

***

#### `gift_card.enabled`

Returns true if the card is enabled, or false if the card is disabled.

***

#### `gift_card.expired`

Returns true if the card is expired, or false if the card is not.

***

#### `gift_card.expires_on`

Returns the expiration date of the gift card

***

#### `gift_card.initial_value`

Returns the initial amount of money on the gift card.

***

#### `gift_card.properties`

Returns the line item properties assigned to the gift card when it was added to the cart.

***

#### `gift_card.url`

Returns the unique URL that links to the gift card's page on the shop (rendered through gift_card.liquid).

