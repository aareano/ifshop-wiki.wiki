This drop is does _not_ correspond to a Shopify liquid drop.

This drop corresponds to `refund_line_items` in [Shopify's API](https://help.shopify.com/api/reference/refund#properties).

#### additional properties
_none_

#### missing properties
_none_

***

* [refund_line_item.id](https://github.com/aareano/ifshop-wiki/wiki/refund_line_item#refund_line_itemid)
* [refund_line_item.line_item](https://github.com/aareano/ifshop-wiki/wiki/refund_line_item#refund_line_itemline_item)
* [refund_line_item.line_item_id](https://github.com/aareano/ifshop-wiki/wiki/refund_line_item#refund_line_itemline_item_id)
* [refund_line_item.quantity](https://github.com/aareano/ifshop-wiki/wiki/refund_line_item#refund_line_itemquantity)

***

#### `refund_line_item.id`

Returns the unique identifier of the refund line item. This is used for Shopify's API purposes.

***

#### `refund_line_item.line_item`

Returns the single line_item drop being returned.

***

#### `refund_line_item.line_item_id`

Returns the id of the related line_item. This is used for Shopify's API purposes.


***

#### `refund_line_item.quantity`

Returns the quantity in the line_item.
