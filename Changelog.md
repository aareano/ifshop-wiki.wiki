### v3, not yet published
* Update in how liquid data is accessed. Right now, if, for example, you have a rule triggered when "an order is created", you could access the order's name with just `name`. This is the way liquid drop/attribute access works in [Shopify's notification emails](https://help.shopify.com/manual/sell-online/notifications/email-variables#order-fulfillment). That was the original use of liquid in ifshop; since then, it has expanded dramatically. To increase the intuition behind variable access, **#v3** will introduce liquid drop/attribute access through the top-level drop defined for each event class. So, if the event class is "orders", you will be able to access the order name through `order.name` in addition to `name`.

### v2, published 10/21/2016
* Ordered action sequences
* On-off toggle for specific actions in addtion to the rule on-off toggle for finer grained control
* Conditions applied to specific actions instead of the rule as a whole
* New action "Continue" to act as a filter for an action sequence
* Customizable action description
* Success indicator for activity log
* Liquid support for action condition and action descrition fields
* Cleaner UI
* Faster UI
* More robust server logic

### v1, published 09/01/2016
* Base feature-set

---

[Drop me a line](mailto:contact@ifshop.io?Subject=Feature%20Request) if you think of a change or update you'd like to see.