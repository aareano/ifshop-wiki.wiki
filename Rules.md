ifshop was so named because it gets at the heart of what the tool does: if-this-then-that automation.

This automation is encapsulated in a _rule_. A rule comprises an event and a sequence of zero or more actions. The event triggers the rule, which then executes the action.

To create a rule, use the new rule card located at the top of any [rule summary page](https://github.com/aareano/ifshop-wiki/wiki/Rule-Summary-Pages). The **New Rule** button will create the rule, which will be displayed along with the rest of the rules. Click on it to get to the expanded, editable view. Alternatively, you can copy an exiting rule using any rule's menu.

### The rule edit page

This is any page with a URL ending in `/rules/rule_id`, where `rule_id` is a number in the URL.

This page can be used to craft and mold the rule to your liking.
* Edit the rule's **title** for recognizing a rule at a glance. This title will also appear in the activity log when the actions from the rule are executed.
* Add **ifshop tags** to your rule (through the rule's menu) to organize your rules into categories. More on this (here)[https://github.com/aareano/ifshop-wiki/wiki/ifshop_tags].
* The event cannot be changed - if you want a different event, go ahead and make a new rule with that event.
* Add as many actions to your rule as you want. If the rule is toggled on, they'll be executed in order (top to bottom).
* Conditions are what make ifshop really useful. Instead of taking an action on every broadly sweeping event (like order creation), you can focus in an pinpoint the events you really care about.
* The rule's action lives at the bottom of the card. There's an information icon next to the action phrase to give you hints about how to use the action.

And the very bottom is [a menu](https://design.google.com/icons/#ic_more_vert) that allows you to delete the rule and edit the rule's ifshop tags.

_Important: any and all changes you make to the rule will be saved automatically. There's no "save" button - just glance up in the top right corner to see that your changes have been saved._