This drop is corresponds to [Shopify's](https://help.shopify.com/themes/liquid/objects/transaction).

#### missing properties
_none_

#### additional properties
_none_

***

* [transaction.amount](https://github.com/aareano/ifshop-wiki/wiki/transaction#transactionamount)
* [transaction.created_at](https://github.com/aareano/ifshop-wiki/wiki/transaction#transactioncreated_at)
* [transaction.gateway](https://github.com/aareano/ifshop-wiki/wiki/transaction#transactiongateway)
* [transaction.id](https://github.com/aareano/ifshop-wiki/wiki/transaction#transactionid)
* [transaction.kind](https://github.com/aareano/ifshop-wiki/wiki/transaction#transactionkind)
* [transaction.name](https://github.com/aareano/ifshop-wiki/wiki/transaction#transactionname)
* [transaction.payment_details](https://github.com/aareano/ifshop-wiki/wiki/transaction#transactionpayment_details)
* [transaction.receipt](https://github.com/aareano/ifshop-wiki/wiki/transaction#transactionreceipt)
* [transaction.status](https://github.com/aareano/ifshop-wiki/wiki/transaction#transactionstatus)
* [transaction.status_label](https://github.com/aareano/ifshop-wiki/wiki/transaction#transactionstatus_label)

***

#### `transaction.id`

Returns a unique numeric identifier for the transaction.

***

#### `transaction.amount`

Returns the amount of the transaction. Use one of the money filters to return the value in a monetary format.

***

#### `transaction.name`

Returns the name of the transaction.

_Input_
```html
{{ transaction.name }}
```

_Output_
```html
c251556901.1
```

***

#### `transaction.status`

Returns the status of the transaction.

***

#### `transaction.status_label`

Returns the translated output of a transaction's status.

_Input_
```html
English: {{ transaction.status }}
French: {{ transaction.status_label }}
```

_Output_
```html
English: Success
French: Réussite
```

***

#### `transaction.created_at`

Returns the timestamp of when the transaction was created. Use the date filter to format the timestamp.

***

#### `transaction.receipt`

Returns text with information from the payment gateway about the payment receipt. This includes whether the payment was a test case and an authorization code if one was included in the transaction.

***

#### `transaction.kind`

Returns the type of transaction. There are five transaction types:

* `authorization`: the reserving of money that the customer has agreed to pay.
* `capture`: the transfer of the money that was reserved during the authorization stage.
* `sale`: a combination of authorization and capture, performed in one step.
* `void`: the cancellation of a pending authorization or capture.
* `refund`: the partial or full refund of the captured money to the customer.

***

#### `transaction.gateway`

Returns the name of the payment gateway used for the transaction.

_Input_
```html
{{ transaction.gateway }}
```

_Output_
```html
Cash on Delivery (COD)
```

***

#### `transaction.payment_details`

The payment_details drop contains additional properties related to the payment method used in the transaction.
