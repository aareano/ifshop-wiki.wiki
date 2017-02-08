This action allows you to update many many different values on different objects on the fly.

#### A word of warning

This action will generally trigger and cause an update on the object in question (say a particular product). If the event of action that caused the update is "a product is updated", then it will cause the action to run again, and so on in an infinite loop.

This can be avoided by guarding your actions with conditions to prevent this kind of re-run behavior. Either 1) check if the change has already been made, or 2) (if it's the object has tags) tag the product with "if:edited" after the modify action has run and add a condition on the modify action checking for that tag.