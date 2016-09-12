This drop is corresponds to [Shopify's](https://help.shopify.com/themes/liquid/objects/address).

#### missing properties
_none_

#### additional properties
_none_

***

* [billing_address.address1](https://github.com/aareano/ifshop-wiki/wiki/billing_address/#addressaddress1)
* [billing_address.address2](https://github.com/aareano/ifshop-wiki/wiki/billing_address/#addressaddress2)
* [billing_address.city](https://github.com/aareano/ifshop-wiki/wiki/billing_address/#addresscity)
* [billing_address.company](https://github.com/aareano/ifshop-wiki/wiki/billing_address/#addresscompany)
* [billing_address.country](https://github.com/aareano/ifshop-wiki/wiki/billing_address/#addresscountry)
* [billing_address.country_code](https://github.com/aareano/ifshop-wiki/wiki/billing_address/#addresscountry_code)
* [billing_address.first_name](https://github.com/aareano/ifshop-wiki/wiki/billing_address/#addressfirst_name)
* [billing_address.last_name](https://github.com/aareano/ifshop-wiki/wiki/billing_address/#addresslast_name)
* [billing_address.name](https://github.com/aareano/ifshop-wiki/wiki/billing_address/#addressname)
* [billing_address.phone](https://github.com/aareano/ifshop-wiki/wiki/billing_address/#addressphone)
* [billing_address.province](https://github.com/aareano/ifshop-wiki/wiki/billing_address/#addressprovince)
* [billing_address.province_code](https://github.com/aareano/ifshop-wiki/wiki/billing_address/#addressprovince_code)
* [billing_address.street](https://github.com/aareano/ifshop-wiki/wiki/billing_address/#addressstreet)
* [billing_address.zip](https://github.com/aareano/ifshop-wiki/wiki/billing_address/#addresszip)

***

#### `billing_address.name`

Returns the values of the First Name and Last Name fields of the address.

_Input_
```html
Hello, {{ billing_address.name }}
```

_Output_
```html
Hello, Bob Biller
```

***

#### `billing_address.first_name`

Returns the value of the First Name field of the address.

***

#### `billing_address.last_name`

Returns the value of the Last Name field of the address.

***

#### `billing_address.address1`

Returns the value of the Address1 field of the address.

***

#### `billing_address.address2`

Returns the value of the Address2 field of the address.

***

#### `billing_address.street`

Returns the combined values of the Address1 and Address2 fields of the address.

_Input_
```html
{{ billing_address.street }}
```

_Output_
```html
126 York St, Shopify Office
```

***

#### `billing_address.company`

Returns the value of the Company field of the address.

***

#### `billing_address.city`

Returns the value of the City field of the address.

***

#### `billing_address.province`

Returns the value of the Province/State field of the address.

_Input_
```html
{{ billing_address.province }}
```
_Output_
```html
Ontario
```

***

#### `billing_address.province_code`

Returns the abbreviated value of the Province/State field of the address.

_Input_
```html
{{ billing_address.province_code }}
```

_Output_
```html
ON
```

***

#### `billing_address.zip`

Returns the value of the Postal/Zip field of the address.

***

#### `billing_address.country`

Returns the value of the Country field of the address.

_Input_
```html
{{ billing_address.country }}
```

_Output_
```html
Canada
```

#### `billing_address.country_code`

Returns the value of the Country field of the address in ISO 3166-2 standard format.

_Input_
```html
{{ billing_address.country_code }}
```

_Output_
```html
CA
```

***

#### `billing_address.phone`

Returns the value of the Phone field of the address.
