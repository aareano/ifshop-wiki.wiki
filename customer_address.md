This drop is corresponds to [Shopify's](https://help.shopify.com/themes/liquid/objects/customer_address).

#### missing properties
_none_

#### additional properties
_none_

***

* [customer_address.address1](https://github.com/aareano/ifshop-wiki/wiki/customer_address/#customer_addressaddress1)
* [customer_address.address2](https://github.com/aareano/ifshop-wiki/wiki/customer_address/#customer_addressaddress2)
* [customer_address.city](https://github.com/aareano/ifshop-wiki/wiki/customer_address/#customer_addresscity)
* [customer_address.company](https://github.com/aareano/ifshop-wiki/wiki/customer_address/#customer_addresscompany)
* [customer_address.country](https://github.com/aareano/ifshop-wiki/wiki/customer_address/#customer_addresscountry)
* [customer_address.country_code](https://github.com/aareano/ifshop-wiki/wiki/customer_address/#customer_addresscountry_code)
* [customer_address.first_name](https://github.com/aareano/ifshop-wiki/wiki/customer_address/#customer_addressfirst_name)
* [customer_address.id](https://github.com/aareano/ifshop-wiki/wiki/customer_address/#customer_addressid)
* [customer_address.last_name](https://github.com/aareano/ifshop-wiki/wiki/customer_address/#customer_addresslast_name)
* [customer_address.name](https://github.com/aareano/ifshop-wiki/wiki/customer_address/#customer_addressname)
* [customer_address.phone](https://github.com/aareano/ifshop-wiki/wiki/customer_address/#customer_addressphone)
* [customer_address.province](https://github.com/aareano/ifshop-wiki/wiki/customer_address/#customer_addressprovince)
* [customer_address.province_code](https://github.com/aareano/ifshop-wiki/wiki/customer_address/#customer_addressprovince_code)
* [customer_address.street](https://github.com/aareano/ifshop-wiki/wiki/customer_address/#customer_addressstreet)
* [customer_address.zip](https://github.com/aareano/ifshop-wiki/wiki/customer_address/#customer_addresszip)

***

#### `customer_address.name`

Returns the values of the First Name and Last Name fields of the address.

_Input_

```
Hello, {{ customer_address.name }}
```

_Output_

```
Hello, Bob Biller
```

***

#### `customer_address.first_name`

Returns the value of the First Name field of the address.

***

#### `customer_address.id`

Returns the id of customer address.

***

#### `customer_address.last_name`

Returns the value of the Last Name field of the address.

***

#### `customer_address.address1`

Returns the value of the Address1 field of the address.

***

#### `customer_address.address2`

Returns the value of the Address2 field of the address.

***

#### `customer_address.street`

Returns the combined values of the Address1 and Address2 fields of the address.

_Input_

```
{{ customer_address.street }}
```

_Output_

```
126 York St, Shopify Office
```

***

#### `customer_address.company`

Returns the value of the Company field of the address.

***

#### `customer_address.city`

Returns the value of the City field of the address.

***

#### `customer_address.province`

Returns the value of the Province/State field of the address.

Input
{{ customer_address.province }}
Output
Ontario
***

#### `customer_address.province_code`

Returns the abbreviated value of the Province/State field of the address.

_Input_
```
{{ customer_address.province_code }}
```

_Output_
```
ON
```

***

#### `customer_address.zip`

Returns the value of the Postal/Zip field of the address.

***

#### `customer_address.country`

Returns the value of the Country field of the address.

_Input_
```
{{ customer_address.country }}
```

_Output_
```
Canada
```

#### `customer_address.country_code`

Returns the value of the Country field of the address in ISO 3166-2 standard format.

_Input_
```
{{ customer_address.country_code }}
```

_Output_
```
CA
```

***

#### `customer_address.phone`

Returns the value of the Phone field of the address.