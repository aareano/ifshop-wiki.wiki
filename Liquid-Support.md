Liquid is a templating system designed and maintained by Shopify. ifshop mirrors Shopify's use of Liquid almost exactly.

**The basics of Liquid are explained by Shopify [here](https://help.shopify.com/themes/liquid/basics).** The tags, objects (referred to as "drops" in ifshop's documentation), and filters described in Shopify's docs are mirrored in ifshop with the following exceptions:

#### additional filters

The documentation for these filters is coming soon!

* `apply_operation`
* `compact`
* `currency`
* `each`
* `empty?`
* `escape_once`
* `sort_natural`
* `to_handle`
* `url_decode`
* `weight`

#### missing filters
* `asset_img_url`
* `asset_url`
* `camelcase`
* `collection_img_url`
* `customer_login_link`
* `default_errors`
* `default_pagination`
* `file_img_url`
* `file_url`
* `global_asset_url`
* `handle/handleize`
* `hex_to_rgba`
* `highlight`
* `highlight_active_tag`
* `hmac_sha1`
* `hmac_sha256`
* `img_url`
* `index`
* `link_to_add_tag`
* `link_to_remove_tag`
* `link_to_tag`
* `link_to_type`
* `link_to_vendor`
* `md5`
* `money_without_currency`
* `money_without_trailing_zeros`
* `payment_type_img_url`
* `product_img_url`
* `sha1`
* `sha256`
* `shopify_asset_url`
* `url_escape`
* `url_for_type`
* `url_for_vendor`
* `url_param_escape`
* `within`

Drops that are supported will have an entry in the ifshop documentation in the "Liquid" section. If there is not a page for a particular drop it is not (yet) supported.