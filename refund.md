This drop is does _not_ correspond to a Shopify liquid drop.

This drop corresponds to `refund` in [Shopify's API](https://help.shopify.com/api/reference/refund#properties).

#### missing [Shopify email properties](https://help.shopify.com/manual/sell-online/notifications/email-variables#refunds-properties)
The following properties are available in Shopify's email templates, but are not (yet) available in ifshop's email templates.
* `refund.amount`

***

* [refund.created_at](https://github.com/aareano/ifshop-wiki/wiki/refund#refundcreated_at)
* [refund.id](https://github.com/aareano/ifshop-wiki/wiki/refund#refundid)
* [refund.note](https://github.com/aareano/ifshop-wiki/wiki/refund#refundnote)
* [refund.refund_line_items](https://github.com/aareano/ifshop-wiki/wiki/refund#refundrefund_line_items)
* [refund.restock](https://github.com/aareano/ifshop-wiki/wiki/refund#refundrestock)
* [refund.transactions](https://github.com/aareano/ifshop-wiki/wiki/refund#refundtransactions)
* [refund.user_id](https://github.com/aareano/ifshop-wiki/wiki/refund#refunduser_id)

***

#### `refund.created_at`

Returns the date and time when the refund was created, in [ISO 8601 format](https://en.wikipedia.org/wiki/ISO_8601).

***

#### `refund.id`

Returns the unique numeric identifier for the refund. This is used for Shopify's API purposes.

***

#### `refund.note`

Returns the optional note attached to a refund.

***

#### `refund.refund_line_items`

Returns an array of refund_line_item drops, which represent the items that are being refunded.
***

#### `refund.restock`

Returns `true` if the line items were added back to the store inventory, otherwise `false`.

***

#### `refund.transactions`

Returns the an array of transaction drops involved in the refund.

***

#### `refund.user_id`

Returns the unique identifier of the user who performed the refund.
