This drop is does _not_ correspond to a Shopify liquid drop.

This drop corresponds to [Shopify's API](https://help.shopify.com/api/reference/customersavedsearch).

customer_group (CustomerGroup) is the same as customer_saved_search (CustomerSavedSearch)

***

* [customer_group.name](https://github.com/aareano/ifshop-wiki/wiki/customer_group#customer_groupname)
* [customer_group.query](https://github.com/aareano/ifshop-wiki/wiki/customer_group#customer_groupquery)
* [customer_group.customers](https://github.com/aareano/ifshop-wiki/wiki/customer_group#customer_groupcustomers)
* [customer_group.customers_count](https://github.com/aareano/ifshop-wiki/wiki/customer_group#customer_groupcustomers_count)
* [customer_group.all_customers_tags](https://github.com/aareano/ifshop-wiki/wiki/customer_group#customer_groupall_customers_tags)
* [customer_group.shop](https://github.com/aareano/ifshop-wiki/wiki/customer_group#customer_groupshop)

***

#### `customer_group.name`

Returns the name of the group.

***

#### `customer_group.query`

Returns the query of the group

_Input_

```
{{ customer_group.query }}
```

_Output_

```
orders_count:>1
```

***

#### `customer_group.customers`

Returns an array of customers.

***

#### `customer_group.customers_count`

Returns the size of `customer_group.customers`, or nil, if `customer_group.customers` is nil.

***

#### `customer_group.all_customers_tags`

Returns an array of all customer tags in the customer group.

_Input_

```
{{ customer_group.all_customers_tags }}
```

_Output_

```
first_tag, second_tag
```

***

#### `customer_group.shop`

Defined for the following events:
* a customer group is created
* a customer group is updated
* a customer group is deleted

Returns the shop drop.