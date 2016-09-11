This drop is corresponds to [Shopify's](https://help.shopify.com/themes/liquid/objects/address).

#### missing properties
_none_

#### additional properties
_none_

***

* [address.address1](https://github.com/aareano/ifshop-wiki/wiki/address/#addressaddress1)
* [address.address2](https://github.com/aareano/ifshop-wiki/wiki/address/#addressaddress2)
* [address.city](https://github.com/aareano/ifshop-wiki/wiki/address/#addresscity)
* [address.company](https://github.com/aareano/ifshop-wiki/wiki/address/#addresscompany)
* [address.country](https://github.com/aareano/ifshop-wiki/wiki/address/#addresscountry)
* [address.country_code](https://github.com/aareano/ifshop-wiki/wiki/address/#addresscountry_code)
* [address.first_name](https://github.com/aareano/ifshop-wiki/wiki/address/#addressfirst_name)
* [address.last_name](https://github.com/aareano/ifshop-wiki/wiki/address/#addresslast_name)
* [address.name](https://github.com/aareano/ifshop-wiki/wiki/address/#addressname)
* [address.phone](https://github.com/aareano/ifshop-wiki/wiki/address/#addressphone)
* [address.province](https://github.com/aareano/ifshop-wiki/wiki/address/#addressprovince)
* [address.province_code](https://github.com/aareano/ifshop-wiki/wiki/address/#addressprovince_code)
* [address.street](https://github.com/aareano/ifshop-wiki/wiki/address/#addressstreet)
* [address.zip](https://github.com/aareano/ifshop-wiki/wiki/address/#addresszip)

***

#### `address.name`

Returns the values of the First Name and Last Name fields of the address.

_Input_

```
Hello, {{ address.name }}
```

_Output_

```
Hello, Bob Biller
```

***

#### `address.first_name`

Returns the value of the First Name field of the address.

***

#### `address.last_name`

Returns the value of the Last Name field of the address.

***

#### `address.address1`

Returns the value of the Address1 field of the address.

***

#### `address.address2`

Returns the value of the Address2 field of the address.

***

#### `address.street`

Returns the combined values of the Address1 and Address2 fields of the address.

_Input_

```
{{ address.street }}
```

_Output_

```
126 York St, Shopify Office
```

***

#### `address.company`

Returns the value of the Company field of the address.

***

#### `address.city`

Returns the value of the City field of the address.

***

#### `address.province`

Returns the value of the Province/State field of the address.

Input
{{ address.province }}
Output
Ontario
***

#### `address.province_code`

Returns the abbreviated value of the Province/State field of the address.

_Input_
```
{{ address.province_code }}
```

_Output_
```
ON
```

***

#### `address.zip`

Returns the value of the Postal/Zip field of the address.

***

#### `address.country`

Returns the value of the Country field of the address.

_Input_
```
{{ address.country }}
```

_Output_
```
Canada
```

#### `address.country_code`

Returns the value of the Country field of the address in ISO 3166-2 standard format.

_Input_
```
{{ address.country_code }}
```

_Output_
```
CA
```

***

#### `address.phone`

Returns the value of the Phone field of the address.