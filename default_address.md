This drop is corresponds to [Shopify's](https://help.shopify.com/themes/liquid/objects/customer_address).

#### missing properties
_none_

#### additional properties
_none_

***

* [default_address.address1](https://github.com/aareano/ifshop-wiki/wiki/default_address/#default_addressaddress1)
* [default_address.address2](https://github.com/aareano/ifshop-wiki/wiki/default_address/#default_addressaddress2)
* [default_address.city](https://github.com/aareano/ifshop-wiki/wiki/default_address/#default_addresscity)
* [default_address.company](https://github.com/aareano/ifshop-wiki/wiki/default_address/#default_addresscompany)
* [default_address.country](https://github.com/aareano/ifshop-wiki/wiki/default_address/#default_addresscountry)
* [default_address.country_code](https://github.com/aareano/ifshop-wiki/wiki/default_address/#default_addresscountry_code)
* [default_address.first_name](https://github.com/aareano/ifshop-wiki/wiki/default_address/#default_addressfirst_name)
* [default_address.id](https://github.com/aareano/ifshop-wiki/wiki/default_address/#default_addressid)
* [default_address.last_name](https://github.com/aareano/ifshop-wiki/wiki/default_address/#default_addresslast_name)
* [default_address.name](https://github.com/aareano/ifshop-wiki/wiki/default_address/#default_addressname)
* [default_address.phone](https://github.com/aareano/ifshop-wiki/wiki/default_address/#default_addressphone)
* [default_address.province](https://github.com/aareano/ifshop-wiki/wiki/default_address/#default_addressprovince)
* [default_address.province_code](https://github.com/aareano/ifshop-wiki/wiki/default_address/#default_addressprovince_code)
* [default_address.street](https://github.com/aareano/ifshop-wiki/wiki/default_address/#default_addressstreet)
* [default_address.zip](https://github.com/aareano/ifshop-wiki/wiki/default_address/#default_addresszip)

***

#### `default_address.name`

Returns the values of the First Name and Last Name fields of the address.

_Input_

```
Hello, {{ default_address.name }}
```

_Output_

```
Hello, Bob Biller
```

***

#### `default_address.first_name`

Returns the value of the First Name field of the address.

***

#### `default_address.id`

Returns the id of customer address.

***

#### `default_address.last_name`

Returns the value of the Last Name field of the address.

***

#### `default_address.address1`

Returns the value of the Address1 field of the address.

***

#### `default_address.address2`

Returns the value of the Address2 field of the address.

***

#### `default_address.street`

Returns the combined values of the Address1 and Address2 fields of the address.

_Input_

```
{{ default_address.street }}
```

_Output_

```
126 York St, Shopify Office
```

***

#### `default_address.company`

Returns the value of the Company field of the address.

***

#### `default_address.city`

Returns the value of the City field of the address.

***

#### `default_address.province`

Returns the value of the Province/State field of the address.

Input
{{ default_address.province }}
Output
Ontario
***

#### `default_address.province_code`

Returns the abbreviated value of the Province/State field of the address.

_Input_
```
{{ default_address.province_code }}
```

_Output_
```
ON
```

***

#### `default_address.zip`

Returns the value of the Postal/Zip field of the address.

***

#### `default_address.country`

Returns the value of the Country field of the address.

_Input_
```
{{ default_address.country }}
```

_Output_
```
Canada
```

#### `default_address.country_code`

Returns the value of the Country field of the address in ISO 3166-2 standard format.

_Input_
```
{{ default_address.country_code }}
```

_Output_
```
CA
```

***

#### `default_address.phone`

Returns the value of the Phone field of the address.