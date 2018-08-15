WebSocket connections to the Malachi server are made on port 9001. Messages are sent in JSON format and have the following top-level syntax:

`{
   'type': message-type,
   'subtype': message-subtype,
   'data': message-data
}`

The structure of `message-data` depends on the value of `message-type` and `message-subtype`.  The rest of this page deals with the various types of messages that can be sent and the corresponding structure of `message-data`.

## Type = "command"
### Subtypes:
* **next-slide**: `data = {}` - Advance to next slide in current item, if possible
* **previous-slide**: `data = {}` - Advance to previous slide in current item, if possible
* **next-item**: `data = {}` - Advance to next item in Service, if possible
* **previous-item**: `data = {}` - Advance to previous item in Service, if possible
* **add-item**: 
* **remove-item**: `data = { "index": n }` - Remove item at index `n` from the Service
* **move-item**: `data = { "from-index": m, "to-index": n}` - Remove item at index `m` to index `n` in the Service

## Type = "update"
### Subtypes:
* **service-overview-update**: `data = { "items": [item_1, ..., item_n], "item-index": m, "slide-index": n}` - The Service overview has been updated.  `items` contains the titles of the Service items.  The currently selected service item is given by `item-index` and the currently selected slide is given by `slide-index`.
* **slide-index-update**: `data = { "item-index": m, "slide-index": n }` - The selected slide in the current service item has changed
* **item-index-update**: `data = { "item-index": m, "slide-index": n, "item_slides": [slide_1, ..., slide_n] }` - The current service item has changed. `item_slides` is an array of slides for the current service item.