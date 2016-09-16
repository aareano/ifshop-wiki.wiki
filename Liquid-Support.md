Liquid is a templating system designed and maintained by Shopify. ifshop mirrors Shopify's use of Liquid almost exactly.

**The basics of Liquid are explained by Shopify [here](https://help.shopify.com/themes/liquid/basics).** The tags, objects (referred to as "drops" in ifshop's documentation), and filters described in Shopify's docs are mirrored in ifshop with the following exceptions:

The following filters are not (yet) supported by ifshop:
* `asset_url`
* `asset_img_url`
* `file_url`
* `file_img_url`
* `customer_login_link`
* `global_asset_url`
* `img_url`
* `link_to`
* `link_to_vendor`
* `link_to_type`
* `link_to_tag`
* `link_to_add_tag`
* `link_to_remove_tag`
* `payment_type_img_url`
* `product_img_url`
* `collection_img_url`
* `shopify_asset_url`
* `url_for_type`
* `url_for_vendor`
* `within`
* `money_without_trailing_zeros`
* `money_without_currency`

Drops that are supported will have an entry in the ifshop documentation in the "Liquid" section. If there is not a page for a particular drop it is not (yet) supported.