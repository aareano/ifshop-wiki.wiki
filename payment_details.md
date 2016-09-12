This drop is does _not_ correspond to a Shopify liquid drop.

This drop corresponds to `payment_details` inside [Shopify's API](https://help.shopify.com/api/reference/transaction#properties).

#### additional properties
* `payment_details.credit_card_last_four_digits`

#### missing properties
_none_

***

* [payment_details.avs_result_code](https://github.com/aareano/ifshop-wiki/wiki/payment_details#payment_detailsavs_result_code)
* [payment_details.credit_card_bin](https://github.com/aareano/ifshop-wiki/wiki/payment_details#payment_detailscredit_card_bin)
* [payment_details.credit_card_company](https://github.com/aareano/ifshop-wiki/wiki/payment_details#payment_detailscredit_card_company)
* [payment_details.credit_card_last_four_digits](https://github.com/aareano/ifshop-wiki/wiki/payment_details#payment_detailscredit_card_last_four_digits)
* [payment_details.credit_card_number](https://github.com/aareano/ifshop-wiki/wiki/payment_details#payment_detailscredit_card_number)
* [payment_details.cvv_result_code](https://github.com/aareano/ifshop-wiki/wiki/payment_details#payment_detailscvv_result_code)

***

#### `payment_details.avs_result_code`

The Response code from [AVS the address verification system](https://en.wikipedia.org/wiki/Address_Verification_System). The code is a single letter; see this chart for the codes and their definitions.

***

#### `payment_details.credit_card_bin`

The [issuer identification number](https://en.wikipedia.org/wiki/ISO/IEC_7812) (IIN), formerly known as bank identification number (BIN) ] of the customer's credit card. This is made up of the first few digits of the credit card number.

***

#### `payment_details.credit_card_company`

The name of the company who issued the customer's credit card.

***

#### `payment_details.credit_card_last_four_digits`

Returns the last four digits of `payment_details.credit_card_number`.

***

#### `payment_details.credit_card_number`

The customer's credit card number, with most of the leading digits redacted with Xs.

_Input_

```
{{ payment_details.credit_card_number }}
```

_Output_

```
•••• •••• •••• 4242
```

***

#### `payment_details.cvv_result_code`

The Response code from the credit card company indicating whether the customer entered the [card security code](https://en.wikipedia.org/wiki/Card_security_code), a.k.a. card verification value, correctly. The code is a single letter or empty string; see [this chart](http://www.emsecommerce.net/avs_cvv2_response_codes.htm) for the codes and their definitions.
