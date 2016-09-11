There are 6 tagging actions:

* Tag the customer(s)
* Untag the customer(s)
* Tag the product(s)
* Untag the product(s)
* Tag the order(s)
* Untag the order(s)

Each of these behave the same way:

Write the tags you want to add or remove for the entity (customer, product, or order) in the test field available in the rule's [edit page](https://github.com/aareano/ifshop-wiki/wiki/Rules). To add or remove multiple tags, write each tag separated with a comma. ifshop will automatically adjust your text in the text field to ensure that it is valid. When the rule is triggered, ifshop will add or remove tags according to the rule you configured.

#### Adding tags
* Once the rule has taken action, all of the tags that are listed in the rule will be on the shopify entity (customer, product, or order). Tags will not be duplicated if the tag you want to add is already present.
* Tags will never be removed with an tag-adding action.
* If the entity already has all of the tags you want to add, the rule will take no action. This means the rule occurrence will not be added to your ifshop activity log since the rule didn't actually make any changes.

#### Removing tags
* Once the rule has taken action, none of the tags that are listed in the rule will be on the shopify entity (customer, product, or order).
* Tags will never be added with an tag-removing action.
* If the entity has none of the tags you want to remove, the rule will take no action. This means the rule occurrence will not be added to your ifshop activity log since the rule didn't actually make any changes.