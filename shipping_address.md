This drop is corresponds to [Shopify's](https://help.shopify.com/themes/liquid/objects/address).

#### missing properties
_none_

#### additional properties
_none_

***

* [shipping_address.address1](https://github.com/aareano/ifshop-wiki/wiki/shipping_address/#addressaddress1)
* [shipping_address.address2](https://github.com/aareano/ifshop-wiki/wiki/shipping_address/#addressaddress2)
* [shipping_address.city](https://github.com/aareano/ifshop-wiki/wiki/shipping_address/#addresscity)
* [shipping_address.company](https://github.com/aareano/ifshop-wiki/wiki/shipping_address/#addresscompany)
* [shipping_address.country](https://github.com/aareano/ifshop-wiki/wiki/shipping_address/#addresscountry)
* [shipping_address.country_code](https://github.com/aareano/ifshop-wiki/wiki/shipping_address/#addresscountry_code)
* [shipping_address.first_name](https://github.com/aareano/ifshop-wiki/wiki/shipping_address/#addressfirst_name)
* [shipping_address.last_name](https://github.com/aareano/ifshop-wiki/wiki/shipping_address/#addresslast_name)
* [shipping_address.name](https://github.com/aareano/ifshop-wiki/wiki/shipping_address/#addressname)
* [shipping_address.phone](https://github.com/aareano/ifshop-wiki/wiki/shipping_address/#addressphone)
* [shipping_address.province](https://github.com/aareano/ifshop-wiki/wiki/shipping_address/#addressprovince)
* [shipping_address.province_code](https://github.com/aareano/ifshop-wiki/wiki/shipping_address/#addressprovince_code)
* [shipping_address.street](https://github.com/aareano/ifshop-wiki/wiki/shipping_address/#addressstreet)
* [shipping_address.zip](https://github.com/aareano/ifshop-wiki/wiki/shipping_address/#addresszip)

***

#### `shipping_address.name`

Returns the values of the First Name and Last Name fields of the address.

_Input_
```html
Hello, {{ shipping_address.name }}
```

_Output_
```html
Hello, Bob Biller
```

***

#### `shipping_address.first_name`

Returns the value of the First Name field of the address.

***

#### `shipping_address.last_name`

Returns the value of the Last Name field of the address.

***

#### `shipping_address.address1`

Returns the value of the Address1 field of the address.

***

#### `shipping_address.address2`

Returns the value of the Address2 field of the address.

***

#### `shipping_address.street`

Returns the combined values of the Address1 and Address2 fields of the address.

_Input_
```html
{{ shipping_address.street }}
```

_Output_
```html
126 York St, Shopify Office
```

***

#### `shipping_address.company`

Returns the value of the Company field of the address.

***

#### `shipping_address.city`

Returns the value of the City field of the address.

***

#### `shipping_address.province`

Returns the value of the Province/State field of the address.

_Input_
```html
{{ shipping_address.province }}
```
_Output_
```html
Ontario
```

***

#### `shipping_address.province_code`

Returns the abbreviated value of the Province/State field of the address.

_Input_
```html
{{ shipping_address.province_code }}
```

_Output_
```html
ON
```

***

#### `shipping_address.zip`

Returns the value of the Postal/Zip field of the address.

***

#### `shipping_address.country`

Returns the value of the Country field of the address.

_Input_
```html
{{ shipping_address.country }}
```

_Output_
```html
Canada
```

#### `shipping_address.country_code`

Returns the value of the Country field of the address in ISO 3166-2 standard format.

_Input_
```html
{{ shipping_address.country_code }}
```

_Output_
```html
CA
```

***

#### `shipping_address.phone`

Returns the value of the Phone field of the address.
