There are 6 tagging actions:

* Tag the customer(s)
* Untag the customer(s)
* Tag the product(s)
* Untag the product(s)
* Tag the order(s)
* Untag the order(s)

Each of these behave the same way:

Write the tags you want to add to/remove from the entity (customer, product, or order) in the text field in the lower portion of the tagging action you want to edit. To add or remove multiple tags with a single action, write a list of tags separated with a comma. Examples:
* first-time-customer
* high-priority, 1000-club, 5-year-customer

_Hint: ifshop will automatically format your text in the text field to ensure that it is valid._

#### Notes about adding tags
Tags will not (indeed, cannot) be duplicated, so if you try to add a tag that's already present on the customer/product/order, the action will still run (and consequently appear in your activity log), but it will have no effect.

Tags will never be removed with an tag-adding action.

#### Notes about removing tags

If the entity has none of the tags you want to remove, the action will still run (and consequently appear in your activity log), but it will have no effect.

Tags will never be added with an tag-removing action.