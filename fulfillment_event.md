This drop is does _not_ correspond to a Shopify liquid drop.

This drop corresponds to [Shopify's API](https://help.shopify.com/api/reference/fulfillmentevent).

***

* [fulfillment_event.status](https://github.com/aareano/ifshop-wiki/wiki/fulfillment_event#fulfillment_eventstatus)
* [fulfillment_event.message](https://github.com/aareano/ifshop-wiki/wiki/fulfillment_event#fulfillment_eventmessage)
* [fulfillment_event.happened_at](https://github.com/aareano/ifshop-wiki/wiki/fulfillment_event#fulfillment_eventhappened_at)
* [fulfillment_event.city](https://github.com/aareano/ifshop-wiki/wiki/fulfillment_event#fulfillment_eventcity)
* [fulfillment_event.province](https://github.com/aareano/ifshop-wiki/wiki/fulfillment_event#fulfillment_eventprovince)
* [fulfillment_event.country](https://github.com/aareano/ifshop-wiki/wiki/fulfillment_event#fulfillment_eventcountry)
* [fulfillment_event.zip](https://github.com/aareano/ifshop-wiki/wiki/fulfillment_event#fulfillment_eventzip)
* [fulfillment_event.address1](https://github.com/aareano/ifshop-wiki/wiki/fulfillment_event#fulfillment_eventaddress1)
* [fulfillment_event.latitude](https://github.com/aareano/ifshop-wiki/wiki/fulfillment_event#fulfillment_eventlatitude)
* [fulfillment_event.longitude](https://github.com/aareano/ifshop-wiki/wiki/fulfillment_event#fulfillment_eventlongitude)
* [fulfillment_event.estimated_delivery_at](https://github.com/aareano/ifshop-wiki/wiki/fulfillment_event#fulfillment_eventestimated_delivery_at)

***

#### `fulfillment_event.status`

Returns the status of the fulfillment event. The valid values are:

* `confirmed`: The shipping carrier confirms that they have received the shipment request.
* `in_transit`: The shipment has been received by the shipping carrier and it is on its way to its destination.
* `out_for_delivery`: The shipment has been received at the facility which will deliver the mailpiece.
* `delivered`: The shipment has been scanned at the final delivery address.
* `failure`: For whatever reason, the shipping carrier failed to deliver the shipment.

***

#### `fulfillment_event.message`

Returns the arbitrary message describing the status. Can be provided by a shipping carrier.

_Input_

```html
{{ fulfillment_event.message }}
```

_Output_

```html
The package was just delivered.
```

***

#### `fulfillment_event.happened_at`

Returns the date and time when the fulfillment event occurred.

_Input_

```html
{{ fulfillment_event.happened_at }}
```

_Output_

```html
12:00:00 AM, 01/01/16
```

***

#### `fulfillment_event.city`

Returns the city in which the fulfillment event occurred.

***

#### `fulfillment_event.province`

Returns the province in which the fulfillment event occurred.

***

#### `fulfillment_event.country`

Returns the country in which the fulfillment event occurred.

***

#### `fulfillment_event.zip`

Returns the zip code in the location in which the fulfillment event occurred.

***

#### `fulfillment_event.address1`

Returns the fulfillment event's street address.

***

#### `fulfillment_event.latitude`

Returns the geographic coordinate specifying the north/south location of a fulfillment event.

***

#### `fulfillment_event.longitude`

Returns the geographic coordinate specifying the east/west location of a fulfillment event.

***

#### `fulfillment_event.estimated_delivery_at`

Returns the date and time when the fulfillment is estimated to be delivered.

_Input_

```html
{{ fulfillment_event.estimated_delivery_at }}
```

_Output_

```html
12:00:00 AM, 01/01/16
```
