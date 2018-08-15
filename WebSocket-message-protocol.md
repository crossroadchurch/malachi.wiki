WebSocket connections to the Malachi server are made on port 9001. Requests and responses are JSON encoded and follow the following rules:

* All requests may only contain a single action (reflecting the flux architecture)
* All requests must be validated by the server before being publicly broadcast
* All requests must have both **action** and **params** attributes
* All **action** values must be strings
* All **params** values must be object (empty objects if necessary)

## Requests
This section details the various requests that clients can make and the corresponding structure of `params`.

* **command.next-slide**: `params = {}` - Advance to next slide in current item, if possible
* **command.previous-slide**: `params = {}` - Advance to previous slide in current item, if possible
* **command.next-item**: `params = {}` - Advance to next item in Service, if possible
* **command.previous-item**: `params = {}` - Advance to previous item in Service, if possible
* **command.add-item**: 
* **command.remove-item**: `params = { "index": n }` - Remove item at index `n` from the Service
* **command.move-item**: `params = { "from-index": m, "to-index": n}` - Remove item at index `m` to index `n` in the Service

## Responses
* **update.service-overview-update**: `params = { "items": [item_1, ..., item_n], "item-index": m, "slide-index": n}` - The Service overview has been updated.  `items` contains the titles of the Service items.  The currently selected service item is given by `item-index` and the currently selected slide is given by `slide-index`.
* **update.slide-index-update**: `params = { "item-index": m, "slide-index": n }` - The selected slide in the current service item has changed
* **update.item-index-update**: `params = { "item-index": m, "slide-index": n, "item_slides": [slide_1, ..., slide_n] }` - The current service item has changed. `item_slides` is an array of slides for the current service item.