# Modifiable fields

## Transaction

none

## SmartCollection

all the same as CustomCollection.

## Shop

none

## ShippingZone

none

## Refund

none

## ProductVariant

(didn't check all of these, just assuming...)

- `option1`
- `price`
- `metafields`
- `title`?
- `sku`?
- `position`
- `grams`?
- `inventory_policy`?
- `compare_at_price`?
- `fulfillment_service`?
- `inventory_management`?
- `option2`
- `option3`
- `taxable`?
- `barcode`?
- `image_id`
- `weight`?
- `weight_unit`?
- `requires_shipping`?
- `inventory_quantity_adjustment` (more of a method than a field)
- `inventory_quantity`
- `old_inventory_quantity`

## ProductImage

- `position`
- `metafields`
- `variant_ids`
- `src`

***

# `product`

#### `product.metafields`

Modify this using the template.

#### `product.published_at`

Set this field to `nil` to unpublish the product.

- `metafields_global_title_tag`
- `metafields_global_description_tag`
- `tags`
- `title`

**Warning:** If you update `product.images` or `product.variants`, any images or variants not included in their respective update will be permanently removed.

## OrderRisk

[risk levels](https://ecommerce.shopify.com/c/shopify-apis-and-technology/t/get-order-risk-level-367745)

- `message`
- `recommendation`
- `source`
- `cause_cancel`
- `score`


## Order

- `buyer_accepts_marketing` ("true"/"false")
- `customer` (null) (remove association only)
- `email`
- `metafields` (hash)
- `note`
- `note_attributes` (hash)
- `shipping_address`
- `tags`

## GiftCard

- `expires_on`
- `note`
- `balance`?
- `currency`
- `disable` (permanent) (POST)

## FulfillmentService

There's some stuff here, but I don't know if I want to do this one.

## FulfillmentEvent

none

## Fulfillment

There may be other mutable fields..hard to work with.

- [`tracking_numbers`](https://github.com/Shopify/shopify_api/issues/142)
- `tracking_company`

## Discount

These are hard to work with...couldn't get one through the API.

- `enable` (POST)
- `disable` (POST)
- `can` only change by destroying/recreating

## CustomerSavedSearch

- `name`
- `query`

## CustomerAddress

- `first_name`
- `last_name`
- `company`
- `address1`
- `address2`
- `city`
- `province`
- `country`
- `zip`
- `phone`
- `name`
- `province_code`
- `country_code`
- `country_name`
- `default`
- `assign` new default address to customer
- `bulk` operations

## Customer

- `metafields`
- `email`
- `note`
- `tags`
- `first_name`
- `last_name`
- `accepts_marketing`

## CustomCollection

- `body_html`
- `published` ("true"/"false")
- `handle`
- `title`
- `sort_order`
- `image`
- `published_scope`
- `template_suffix`
- `collects` (add/removing products)
- `product` sort_value
- `product` position
- `metafields`
- `published`

## Checkout

- `shipping_line`
  - `handle`
- `shipping_address`
- `email`
- `reservation_time` (seconds)
