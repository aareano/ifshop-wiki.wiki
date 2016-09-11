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

_Careful: If all the the To** addresses are removed, the email will not be sent, though the entry will appear in your activity log._

_Roadmap: Soon I the activity log will show whether a rule executed successfully or not._

#### Liquid

All fields have pretty close to full support for liquid templating ([docs](https://help.shopify.com/themes/liquid)). For exact details on what's support and what isn't, here's the [spec](https://github.com/aareano/ifshop-wiki/wiki/Liquid-Support).

_Worthwhile: For examples on email templates, check out your shop's notification settings page at Settings > Notifications._

There are a few pieces of Shopify's email liquid templating set-up that are not accessible from Shopify's API.
The three liquid variables available in all of Shopify's email template:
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

#### Cationary Notes

Since ifshop is not hosted by shopify itself, URLs need to be [absolute instead of relative](https://www.google.com/search?q=absolute+vs+relative+url&oq=absolute+vs+relative+url&aqs=chrome..69i57j69i59j69i60l2.300j0j1&sourceid=chrome&ie=UTF-8). For example to include a stylesheet in your email:
* In emails sent by Shopify, you would write:
  * \<link rel="stylesheet" type="text/css" href="/assets/notifications/styles.css">
* In email sent by ifshop, you need an absolute URL:
  * \<link rel="stylesheet" type="text/css" href="https://myshop.myshopify.com/assets/notifications/styles.css">

Liquid [url filters](https://help.shopify.com/themes/liquid/filters/url-filters) are not supported (yet) by ifshop.