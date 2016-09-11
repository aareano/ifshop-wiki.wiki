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

All fields have full support for [liquid templating](https://help.shopify.com/themes/liquid).