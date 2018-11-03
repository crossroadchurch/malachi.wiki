# Connection types
The type of websocket is registered at connection time by the path used to connect, e.g. `ws://path.to.server:9001/display` would indicate that this websocket connection is for a `display`.  The table below specifies the current list of permitted types:

* `app` - an instance of malachi-app for controlling the service
* `control` - a device displaying music to musicians with the ability to control the service remotely
* `display` - a device displaying words to the congregation
* `music` - a device displaying music to musicians
* `singers` - a device displaying words to musicians

# Data flow
We want to minimize the amount of data sent by the server to websockets to reduce the network load.  The table below specifies what data each type of websocket receives:

| Data            | `app`     | `control`  | `display` | `music`   | `singers` | Details |
| --------------- | --------- | ---------- | --------- | --------- | --------- | ------- |
| `item-index`    | Yes       | Yes        | Yes       | Yes       | Yes       | (int) Current item index |
| `slide-index`   | Yes       | Yes        | Yes       | Yes       | Yes       | (int) Current slide index |
| `style-list`    | Yes       | No         | No        | No        | No        | (JSON array) All global styles |
| `current-style` | Yes       | No         | Yes       | No        | No        | (JSON) The current global style |
| `screen-state`  | Yes       | Yes        | Yes       | No        | No        | ("on", "off") Main display screen state |