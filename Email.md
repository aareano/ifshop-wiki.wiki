The email action is available for all events.

Emails have 6 text fields:
* From
  * This field is not editable - emails will always be sent from an ifshop address.
* Reply To
  * This field is the 'To' address(es) that a reply email would be sent to. This should probably be your shop's customer-facing contact address or something similar.
* To
* Cc
* Bcc
* Subject
* Body

The following fields support multiple addresses:
* Reply To, To, Cc, Bcc

Any address that is invalid will be removed from the field upon sending or preview.

The following fields must have at least one address in them for the email to be sent:
* Reply To, To

_Careful: If all the the 'To' addresses are removed, the email will not be sent, though the entry will appear in your activity log._

_Roadmap: Soon the activity log will show whether a rule executed successfully or not._

### Helpful Hints

Since ifshop is not hosted by shopify itself, URLs need to be [absolute instead of relative](https://www.google.com/search?q=absolute+vs+relative+url&oq=absolute+vs+relative+url&aqs=chrome..69i57j69i59j69i60l2.300j0j1&sourceid=chrome&ie=UTF-8). For example to include a stylesheet in your email:
* In emails sent by Shopify, you would write:
  * \<link rel="stylesheet" type="text/css" href="/assets/notifications/styles.css">
* In email sent by ifshop, you need an absolute URL:
  * \<link rel="stylesheet" type="text/css" href="https://myshop.myshopify.com/assets/notifications/styles.css">

### Liquid

All fields have pretty close to full support for liquid templating ([docs](https://help.shopify.com/themes/liquid)). For exact details on what's support and what isn't, here's the [spec](https://github.com/aareano/ifshop-wiki/wiki/Liquid-Support).

_Worthwhile: Shopify put together a [tutorial](https://help.shopify.com/manual/sell-online/notifications/edit-template) on building email templates._

_Worthwhile: For examples on email templates, check out your shop's notification settings page at Settings > Notifications._

#### Global Shop Liquid Variables

There are a few pieces of Shopify's email liquid templating set-up that are not accessible from Shopify's API, including the three global shop liquid variables that are available in all of Shopify's email template:
* {{ shop.email_logo_url }}
* {{ shop.email_logo_width }}
* {{ shop.email_accent_color }}

Much as I would like to streamline the processes for you, I cannot. It is up to you to port these values over to ifshop. Here's how:

1. Navigate to your email template settings page (Settings > Notifications)
2. Click the "Customize" button on the top-left
3. {{ shop.email_logo_url }} - Right click on the image of your logo (add a logo if you haven't yet) and select "Copy image address"
4. {{ shop.email_logo_width }} - Copy the "Logo width (pixels)" value
5. {{ shop.email_accent_color }} - Copy the "Accent color" value (including the "#" sign)
6. Go to ifshop and open the edit page of any rule with "send an email" as the action
7. In the rule's edit page, click "EDIT SHOP LIQUID VARIABLES"
8. Paste the value you copied into the correct text field to the right of the equal sign

_Roadmap: Eventually, you'll be able to add, remove and edit entries for your shop's global liquid variables._

### Liquid variables by event

Depending on the event, different liquid variables are exposed for use in the email template. The most relevant drop has all of it's properties exposed directly in the template. For instance, in any customer-related event,
all of the `customer` drop's properties are exposed directly in the template.

_Input_
```html
<p>
    Welcome, {{ name }}, to {{ shop.name }}!
</p>
<p>
    <a href="{{ shop.url }} style="color: {{ shop.email_accent_color }}">Come visit!</a>
</p>
```

_Output_
```html
<p>
    Welcome, Sam Adams, to My Shop!
</p>
<p>
    <a href="http://myshop.myshopify.com/" style="color: #90C3D4">Come visit!</a>
</p>
```

_Note: the `shop` drop is available for _all_ events via `shop.property_name_here`._

See below for how variables are exposed in the email action, according to the event.

***

* [a cart is created](https://github.com/aareano/ifshop-wiki/wiki/email#acartiscreated)
* [a cart is updated](https://github.com/aareano/ifshop-wiki/wiki/email#acartisupdated)
* [a checkout is created](https://github.com/aareano/ifshop-wiki/wiki/email#acheckoutiscreated)
* [a checkout is deleted](https://github.com/aareano/ifshop-wiki/wiki/email#acheckoutisdeleted)
* [a checkout is updated](https://github.com/aareano/ifshop-wiki/wiki/email#acheckoutisupdated)
* [a collection is created](https://github.com/aareano/ifshop-wiki/wiki/email#acollectioniscreated)
* [a product is added or removed from a collection](https://github.com/aareano/ifshop-wiki/wiki/email#aproductisaddedorremovedfromacollection)
* [a collection is deleted](https://github.com/aareano/ifshop-wiki/wiki/email#acollectionisdeleted)
* [a customer group is created](https://github.com/aareano/ifshop-wiki/wiki/email#acustomergroupiscreated)
* [a customer group is updated](https://github.com/aareano/ifshop-wiki/wiki/email#acustomergroupisupdated)
* [a customer group is deleted](https://github.com/aareano/ifshop-wiki/wiki/email#acustomergroupisdeleted)
* [a customer is created](https://github.com/aareano/ifshop-wiki/wiki/email#acustomeriscreated)
* [a customer is deleted](https://github.com/aareano/ifshop-wiki/wiki/email#acustomerisdeleted)
* [a customer is disabled](https://github.com/aareano/ifshop-wiki/wiki/email#acustomerisdisabled)
* [a customer is enabled](https://github.com/aareano/ifshop-wiki/wiki/email#acustomerisenabled)
* [a customer is updated](https://github.com/aareano/ifshop-wiki/wiki/email#acustomerisupdated)
* [a fulfillment event is created](https://github.com/aareano/ifshop-wiki/wiki/email#afulfillmenteventiscreated)
* [a fulfillment event is deleted](https://github.com/aareano/ifshop-wiki/wiki/email#afulfillmenteventisdeleted)
* [a fulfillment is created](https://github.com/aareano/ifshop-wiki/wiki/email#afulfillmentiscreated)
* [a fulfillment is updated](https://github.com/aareano/ifshop-wiki/wiki/email#afulfillmentisupdated)
* [an order is created](https://github.com/aareano/ifshop-wiki/wiki/email#anorderiscreated)
* [an order is deleted](https://github.com/aareano/ifshop-wiki/wiki/email#anorderisdeleted)
* [an order is updated](https://github.com/aareano/ifshop-wiki/wiki/email#anorderisupdated)
* [an order is paid](https://github.com/aareano/ifshop-wiki/wiki/email#anorderispaid)
* [an order is cancelled](https://github.com/aareano/ifshop-wiki/wiki/email#anorderiscancelled)
* [an order is fulfilled](https://github.com/aareano/ifshop-wiki/wiki/email#anorderisfulfilled)
* [an order is partiallyfulfilled](https://github.com/aareano/ifshop-wiki/wiki/email#anorderispartiallyfulfilled)
* [an order transaction is created](https://github.com/aareano/ifshop-wiki/wiki/email#anordertransactioniscreated)
* [a product is created](https://github.com/aareano/ifshop-wiki/wiki/email#aproductiscreated)
* [a product is updated](https://github.com/aareano/ifshop-wiki/wiki/email#aproductisupdated)
* [a product is deleted](https://github.com/aareano/ifshop-wiki/wiki/email#aproductisdeleted)
* [a refund is created](https://github.com/aareano/ifshop-wiki/wiki/email#arefundiscreated)
* [a shop is updated](https://github.com/aareano/ifshop-wiki/wiki/email#ashopisupdated)

***

_Warning: There is extremely limited availability of data for events that have to do with an entity being deleted. This is because Shopify removes the entity from their records before ifshop has a chance to use it in a rule._

***

#### a cart is created

* [cart](https://github.com/aareano/ifshop-wiki/wiki/cart)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### a cart is updated

* [cart](https://github.com/aareano/ifshop-wiki/wiki/cart)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### a checkout is created

* [checkout](https://github.com/aareano/ifshop-wiki/wiki/checkout)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### a checkout is deleted

* [checkout](https://github.com/aareano/ifshop-wiki/wiki/checkout)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### a checkout is updated

* [checkout](https://github.com/aareano/ifshop-wiki/wiki/checkout)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### a collection is created

* [collection](https://github.com/aareano/ifshop-wiki/wiki/collection)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### a product is added or removed from a collection

* [collection](https://github.com/aareano/ifshop-wiki/wiki/collection)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### a collection is deleted

* [collection](https://github.com/aareano/ifshop-wiki/wiki/collection)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### a customer_group is created

* [customer_group](https://github.com/aareano/ifshop-wiki/wiki/customer_group)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### a customer_group is updated

* [customer_group](https://github.com/aareano/ifshop-wiki/wiki/customer_group)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### a customer_group is deleted

* [customer_group](https://github.com/aareano/ifshop-wiki/wiki/customer_group)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### a customer is created

* [customer](https://github.com/aareano/ifshop-wiki/wiki/customer)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### a customer is deleted

* [customer](https://github.com/aareano/ifshop-wiki/wiki/customer)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### a customer is disabled

* [customer](https://github.com/aareano/ifshop-wiki/wiki/customer)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### a customer is enabled

* [customer](https://github.com/aareano/ifshop-wiki/wiki/customer)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### a customer is updated

* [customer](https://github.com/aareano/ifshop-wiki/wiki/customer)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### a fulfillment_event is created

* [order](https://github.com/aareano/ifshop-wiki/wiki/order)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### a fulfillment_event is deleted

* [order](https://github.com/aareano/ifshop-wiki/wiki/order)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### a fulfillment is created

* [order](https://github.com/aareano/ifshop-wiki/wiki/order)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### a fulfillment is updated

* [order](https://github.com/aareano/ifshop-wiki/wiki/order)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### an order is created

* [order](https://github.com/aareano/ifshop-wiki/wiki/order)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### an order is deleted

* [order](https://github.com/aareano/ifshop-wiki/wiki/order)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### an order is updated

* [order](https://github.com/aareano/ifshop-wiki/wiki/order)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### an order is paid

* [order](https://github.com/aareano/ifshop-wiki/wiki/order)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### an order is cancelled

* [order](https://github.com/aareano/ifshop-wiki/wiki/order)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### an order is fulfilled

* [order](https://github.com/aareano/ifshop-wiki/wiki/order)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### an order is partially_fulfilled

* [order](https://github.com/aareano/ifshop-wiki/wiki/order)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### an order_transaction is created

* [order](https://github.com/aareano/ifshop-wiki/wiki/order)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### a product is created

* [product](https://github.com/aareano/ifshop-wiki/wiki/product)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### a product is updated

* [product](https://github.com/aareano/ifshop-wiki/wiki/product)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### a product is deleted

* [product](https://github.com/aareano/ifshop-wiki/wiki/product)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### a refund is created

* [refund](https://github.com/aareano/ifshop-wiki/wiki/refund)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

***

#### a shop is updated

* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)
* [shop](https://github.com/aareano/ifshop-wiki/wiki/shop)

`shop` is listed twice intentionally. The second listing allows global `shop` variables to still be accessed via {{ shop.email_logo_url }}. This is purely to allow for consistency. If you so desired, you _could_ also access these global variables {{ email_logo_url }} for this event alone.
