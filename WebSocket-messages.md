WebSocket connections to the Malachi server are made on port 9001. Requests and responses are JSON encoded and follow the following rules:

* All requests may only contain a single action (reflecting the flux architecture)
* All requests must be validated by the server before being publicly broadcast
* All requests must have both **action** and **params** attributes
* All **action** values must be strings
* All **params** values must be objects (empty objects if necessary)

## Client requests
### Commands

* **command.next-slide**:    
  Advance to next slide in current item, if possible  
  `params = {}`  
  **Server response:** `response.next-slide`
* **command.previous-slide**:  
  Advance to previous slide in current item, if possible  
  `params = {}`  
  **Server response:** `response.previous-slide`
* **command.goto-slide**:  
  Advance to slide `n` in current item, if possible  
  `params = { "index": n }`  
  **Server response:** `response.goto-slide`
* **command.next-item**:  
  Advance to next item in Service, if possible  
 `params = {}`  
  **Server response:** `response.next-item`
* **command.previous-item**:  
  Advance to previous item in Service, if possible  
  `params = {}`  
  **Server response:** `response.previous-item`
* **command.goto-item**:  
  Advance to item `n` in Service, if possible  
  `params = { "index": n }`  
  **Server response:** `response.goto-item`
* **command.add-bible-item**:  
  Adds Bible verse(s) as a new item to the Service, in the specified version between verse_id `m` and `n`  
   `params = { "version": v, "start-verse": m, "end-verse": n }`  
  **Server response:** `response.add-bible-item`
* **command.add-song-item**:  
  Adds a Song with the specified id as a new item to the Service  
  `params = { "song-id": id }`  
  **Server response:** `response.add-song-item`
* **command.add-presentation**:  
  Adds the Presentation at the specified url (if it exists) as a new item to the Service.  The value of `u` should be given relative to the root directory of Malachi (e.g. `./presentations/test.odp`).  
  `params = { "url": u }`  
  **Server response:** `response.add-presentation`
* **command.add-video**:  
  Adds the Video at the specified url (if it exists) as a new item to the Service.  The value of `u` should be given relative to the root directory of Malachi (e.g. `./videos/video1.mp4`).  
  `params = { "url": u }`  
  **Server response:** `response.add-video`
* **command.remove-item**:  
  Remove item at index `n` from the Service  
  `params = { "index": n }`  
  **Server response:** `response.remove-item`
* **command.move-item**:  
  Move item at index `m` to index `n` in the Service  
  `params = { "from-index": m, "to-index": n }`  
  **Server response:** `response.move-item`
* **command.change-bible-version**:  
  Change the version of the current item to `v`.  
  `params = { "version": v }`  
  **Server response:** `response.change-bible-version`
* **command.set-display-state**:  
  Change the state of the main display, currently between `on` and `off`.  
  `params = { "state": "on"|"off" }`  
  **Server response:** `response.set-display-state`
* **command.new-service**:  
  Starts a new (blank) Service.  Server will not do this if the current service is unsaved and will indicate this in the response.  This can be overriden by the `force` parameter.  
  `params = { "force": boolean }`  
  **Server response:** `response.new-service`
* **command.load-service**:  
  Loads the Service contained in the specified JSON file.  The file is stored in the folder `./services/`, relative to the Malachi root folder.  Server will not do this if the current service is unsaved and will indicate this in the response.  This can be overriden by the `force` parameter.  
  `params = { "filename": f, "force": boolean }`  
  **Server response:** `response.load-service`
* **command.save-service**:  
  Saves the Service to its JSON file.  
  `params = {}`  
  **Server response**: `response.save-service`
* **command.save-service-as**:  
  Saves the Service to the specified JSON file.  The file will be saved in the folder `./services/`, relative to the Malachi root folder.  
  `params = { "filename": f }`  
  **Server response**: `response.save-service`
* **command.edit-style-param**:  
  Set the value of global style parameter `p` to a new value of `v`.  
  `params = { "param": p, "value": v }`  
  **Server response**: `response.edit-style-param`
* **command.edit-style-params**:  
  Set multiple style parameters simultaneously.  
  `params = { "style_params": [ { "param": p1, "value": v1 }, ..., { "param": p_n, "value": v_n } ] }`   
  **Server response**: `response.edit-style-params`
* **command.create-song**:  
  Creates a new song with title `t` (cannot be an empty string) and optional song data, stored as a JSON dict in `f`.  Any unrecognised keys in `f` are ignored.  The possible keys in `f` are listed below:  
  * `author`: The song's author(s)  
  * `song_key`:  The key of the song  
  * `transpose_by`:  The tranpose amount - must be an integer  
  * `lyrics_chords`:  Lyrics and, optionally, chords for this song.  This is a JSON array of song sections, each section having the form (for example) `{"part": "v1", "lines": [line_1, ..., line_n]}`.  Lines can contain either lyrics, chords or a mandatory slide break.  A chord line is indicated with a closing `@` and the chords refer to the next line of lyrics.  Lyric lines can be padded with `#` to make the lyrics fit the chords on the previous line.  A mandatory slide break line is just `[br]`.  If chords are used at any point in `lyrics_chords` then `song_key` must be included.  
  * `verse_order`:  The running order for this song (e.g. `V1 C1 V2 C1`)  
  * `song_book_name`:  Name of song book where this song is found  
  * `song_number`:  Song number of this song  
  * `copyright`:  Copyright information for this song  

  `params = { "title": t, "fields": f }`  
  **Server response**: `response.create-song`
* **command.edit-song**:  
  Edits the song with id `i`, using the field data stored in the JSON dict `f`.  The possible keys in `f` are the same as those in **command.create-song**, with the addition of `title`, which cannot be empty.  Any fields not referenced in `f` retain their existing value and any unrecognised keys in `f` are ignored.  
  `params = { "song-id": i, "fields": f }`  
  **Server response**: `response.edit-song`
* **command.play-video**:  
  Send trigger to all media clients to play the current video.  The trigger is only sent if the current item is a video.  
  `params = {}`  
  **Trigger**: `trigger.play-video`  
  **Server response**: `response.play-video`
* **command.pause-video**:  
  Send trigger to all media clients to pause the current video.  The trigger is only sent if the current item is a video.  
  `params = {}`  
  **Trigger**: `trigger.pause-video`  
  **Server response**: `response.pause-video`
* **command.stop-video**:  
  Send trigger to all media clients to stop the current video.  The trigger is only sent if the current item is a video.  
  `params = {}`  
  **Trigger**: `trigger.stop-video`  
  **Server response**: `response.stop-video`
* **command.seek-video**:  
  Send trigger to all media clients to seek to a specific time, `t` (in seconds), in the current video.  The trigger is only sent if the current item is a video and `t` is a valid number of seconds for this video.  
  `params = { "seconds": t }`  
  **Trigger**: `trigger.seek-video`  
  **Server response**: `response.seek-video`
* **command.start-presentation**:  
  Start running the current presentation in LibreOffice. 
  `params = {}`  
  **Server response**: `response.start-presentation`
* **command.stop-presentation**:  
  Stop running the current presentation in LibreOffice.  
  `params = {}`  
  **Server response**: `response.stop-presentation`
* **command.next-presentation-slide**:  
  Advance to the next presentation slide / animation in LibreOffice.  
  `params = {}`  
  **Server response**: `response.next-presentation-slide`
* **command.prev-presentation-slide**:  
  Advance to the previous presentation slide / animation in LibreOffice.  
  `params = {}`  
  **Server response**: `response.prev-presentation-slide`
* **command.transpose-up**:  
  Transpose the current song up by one semitone.  
  `params = {}`  
  **Server response**: `response.transpose-up`
* **command.transpose-down**:  
  Transpose the current song down by one semitone.  
  `params = {}`  
  **Server response**: `response.transpose-down`
* **command.transpose-by**:  
  Transpose the current song up by `amount` semitones.  
  `params = { "amount": n }`  
  **Server response**: `response.transpose-by`
* **command.start-capture**:  
  Start capturing the specified monitor, output to be displayed on clients that use the /monitor websocket.  
  `params = { "monitor": m }`  
  **Server response**: `response.start-capture`
* **command.stop-capture**:  
  Stop any capturing that is taking place.  
  `params = {}`  
  **Server response**: `response.stop-capture`
* **command.change-capture-monitor**:  
  Change the currently selected capture monitor to monitor `m`.  
  `params = { "monitor": m }`  
  **Server response**: `response.change-capture-monitor`
* **command.change-capture-rate**:  
  Change the screen capturing rate to one frame every `r` milliseconds.  
  `params = { "rate": r }`  
  **Server response**: `response.change-capture-rate`
* **command.unlock-socket**:  
  Indicate to the server that the client has fully received a capture and is ready to receive another.  
  `params = {}`  
  **Server response**: `response.unlock-socket`
* **command.start-countdown**:  
  Send trigger to all media clients to start a countdown to the time `hr:min`.  If the screen state is on, or a foreground video is playing, the client does not display the countdown; this does not raise an exception.  
  `params = { "hr": hr, "min": min }`  
  **Trigger**: `trigger.start-countdown`  
  **Server response**: `response.start-countdown`
* **command.clear-countdown**:  
  Send trigger to all media clients to clear any running countdown.  
  `params = {}`  
  **Trigger**: `trigger.clear-countdown`  
  **Server response**: `response.clear-countdown`
* **command.set-loop**:  
  Set the currently playing looped video background to `u`.  The value of `u` should be given relative to the root directory of Malachi (e.g. `./loops/loop1.mp4`).  
  `params = { "url": u }`  
  **Server response**: `response.set-loop`
* **command.clear-loop**:  
  Clear the currently playing looped video background so there is no looped video playing at all.  
  `params = {}`  
  **Server response**: `response.clear-loop`
* **command.restore-loop**:  
  Restore the looped video background on any connected screens.  
  `params = {}`  
  **Server response**: `response.restore-loop`
* **client.set-capo**:  
  Set the capo for this client to `n`.    
  `params = { "capo": n }`  
  **Server response:** `update.item-index-update` is sent, but only to the client issuing the request

### Queries
* **query.bible-by-text**:  
  Search for the text `t` in the specified Bible version `v`.  
  `params = { "version": v, "search-text": t }`  
  **Server response:** `result.bible-verses`
* **query.bible-by-ref**:  
  Search for the reference `r` in the specified Bible version `v`.  
  `params = { "version": v, "search-ref": r }`  
  **Server response:** `result.bible-verses`
* **query.song-by-text**:  
  Search for the text `t` in the titles and lyrics of the song database.  
  `params = { "search-text": t }`  
  **Server response:** `result.song-titles`

### Data requests
* **request.full-song**:  
  Request all data held on the Song with the specified id.  
  `params = { "song-id": id }`  
  **Server response:** `result.song-details`
* **request.bible-versions**:  
  Requests all Bible versions that can be used.  
  `params = {}`  
  **Server response:** `result.bible-versions`
* **request.bible-books**:  
  Request book names for the specified version of the Bible.  
  `params = { "version": v }`  
  **Server response:** `result:bible-books`
* **request.chapter-structure**:  
  Request chapter structure for the specified version of the Bible.  
  `params = { "version": v }`  
  **Server response:** `result.chapter-structure`
* **request.all-presentations**:  
  Request all presentations stored in `./presentations/`  
  `params = {}`  
  **Server response:** `result.all-presentations`
* **request.all-videos**:  
  Request all videos stored in `./videos/`  
  `params = {}`  
  **Server response:** `result.all-videos`
* **request.all-services**:  
  Request all services stored in `./services/`  
  `params = {}`  
  **Server response:** `result.all-services`
* **request.all-loops**:  
  Request all loop videos stored in `./loops/`  
  `params = {}`  
  **Server response:** `result.all-loops`
* **request.all-backgrounds**:  
  Request all background URLs  stored in `./backgrounds/`  
  `params = {}`  
  **Server response:** `result.all-backgrounds`
* **request.capture-update**:  
  Request the current screen capture image.  Sending this request will lock this socket, preventing it from receiving any further capture updates which can cause server runtime errors.  Clients should send `command.unlock-socket` once the response `result.capture-update` has been fully received in order to unlock the socket and receive further frames.    Depending on network latency this may result in the client dropping some capture frames.  
  `params = {}`  
  **Server response:** `result.capture-update`

## Server responses and messages
### JSON parsing errors
* **error.json**:  
  This is generated if an invalid message is sent to the server.  A message is classified as invalid if it either (a) is not JSON encoded, (b) doesn't have `action` and `params` keys, (c) `action` is not a valid command string, or (d) not all the required `params` have been provided for the specified `action`.  
  `params = { "status": decode-error | missing-keys | invalid-command | missing-params, "details": text }`

### Service and slide updates
* **update.service-overview-update**:  
  The Service overview has been updated.  `items` contains the titles of the Service items.  The currently selected service item is given by `item-index` and the currently selected slide is given by `slide-index`.  
  `params = { "items": [item_1, ..., item_n], "item-index": m, "slide-index": n}`
* **update.styled-service-overview-update**:  
  The Service overview has been updated.  `items` contains the full JSON versions of the Service items.  The currently selected service item is given by `item-index` and the currently selected slide is given by `slide-index`.  The global style is given in `style`.
  `params = { "items": [item_1, ..., item_n], "item-index": m, "slide-index": n, "style": s}`
* **update.slide-index-update**:  
  The selected slide in the current service item has changed.  
  `params = { "item-index": m, "slide-index": n }`
* **update.item-index-update**:  
  The current service item has changed. `cur_item` is a JSON object containing the `type`, `title` and `slides` of the current item and, for Songs, the `played-key`, `verse-order` and `part-counts`.  
  `params = { "item-index": m, "slide-index": n, "current_item": cur_item }`
* **update.display-state**:  
  The main screen display state has changed.  This is only sent to main screen client(s).  
  `params = { "state": "on"|"off" }`
*  **update.style-update**:  
  The global style has changed, `s` is a JSON object containing details of the new style.  
  `params = { "style": s }`
* **update.video-loop**:  
  The current video loop background has changed to `u`, which can be an empty string to clear the video background.  The width and height of `u` are given by `w` and `h` respectively.  
  `params = { "url": u, "loop-width": w, "loop-height": h }`
* **update.capture-update**:  
  A new capture image `u` has been generated which should be displayed by any client displaying captured images. The width and height of `u` are given by `w` and `h` respectively.  
  `params = { "capture_url": u, "width": w, "height": h }`
* **update.stop-capture**:  
  Any active screen capturing has stopped, so any clients displaying captured images should revert to showing the current service item.  
  `params = {}`
* **update.capture-ready**:  
  Indicates to monitor clients that a new screen capture is ready to be requested.  
  `params = {}`
* **update.capture-rate**:  
  The capture rate for screen captures has been updated to one frame every `r` milliseconds.  
  `params = { "refresh_rate": r }`

### Client connection initialisation
* **update.basic-init**:  
  Sent out when a `basic` websocket connects.  `items` contains the titles of all items in the current service, `c` is a JSON object of the currently selected service item, `n` is the index of the current item in the service and `s` is the index of the current slide in the current item.  
  `params = { "items": [title1, ..., title_n], "current_item": c, "item_index": n, "slide_index": s }`
* **update.leader-init**:  
  Sent out when a `leader` websocket connects.  `items` contains the titles of all items in the current service, `c` is a JSON object of the currently selected service item, `n` is the index of the current item in the service and `s` is the index of the current slide in the current item.  
  `params = { "items": [title1, ..., title_n], "current_item": c, "item_index": n, "slide_index": s }` 
* **update.display-init**:  
  Sent out when a `display` websocket connects.  `items` contains the titles of all items in the current service, `c` is a JSON object of the currently selected service item, `n` is the index of the current item in the service, `m` is the index of the current slide in the current item and `s` is a JSON object of the global style.  
  `params = { "items": [title1, ..., title_n], "current_item": c, "item_index": n, "slide_index": m, "style": s }` 
* **update.app-init**:  
  Sent out when an `app` websocket connects.  `items` contains the titles of all items in the current service, `i` is a JSON object of the currently selected service item, `n` is the index of the current item in the service, `m` is the index of the current slide in the current item and `s` is a JSON object of the global style.  
  `params = { "items": [title1, ..., title_n], "current_item": i, "item_index": n, "slide_index": m, "style": s }`

### Query results
* **result.bible-verses**:  
  Provides the result of a Bible search performed by the client.  `verses` contains all matching verses, each element being an array of the form `[verse_id, book_name, chapter_no, verse_no, verse_text]`.  `status` is `invalid-ref` if an invalid Bible reference has been entered, `invalid-version` if an invalid Bible version has been specified, or `ok` otherwise.  
  `params = { "verses": [], "status": ok | invalid-version | invalid-ref }`
* **result.song-titles**:  
  Provides the result of a Song search performed by the client.  `songs` contains all matching songs, each element being an array of the form `[song_id, song_title]`.  
  `params = { "songs": [] }`
* **result.song-details**:  
  Provides all details about a specified song.  `status` is `invalid-id` if the specified id doesn't exist, `ok` otherwise.  
  `params = { "status": ok | invalid-id, "song-data": {"song-id": id, "title": str, "author": str, "song-key": str, "transpose-by": int, "parts": str, "verse-order": str, "copyright": str, "song-book-name": str, "song-number": str }}`  
`parts` follows the grammar:  
  `<parts> ::= [{"part":"<part-marker>", "data":"<lyrics-chords>"}, ... ]` (JSON array)  
  `<part-marker> ::= v1 | v2 | ... | c1 | c2 | ... | b1 | b2 | ...`  
  `<lyrics-chords> ::= ((<chord-line><lyric-line>) | <lyric-line> | "[br]\n")*`  
  `<chord-line> ::= chords spaced to align with lyrics on following line, finishing with "@\n"`  
  `<lyric-line> ::= lyrics padded with # to align with chords, finishing with "\n"`
* **result.bible-versions**:  
  Provides all valid Bible versions.  
  `params = { "versions": [ version1, ..., version_n ] }`
* **result.bible-books**:  
  Provides the book names for a specified version of the Bible.  `status` is `invalid-version` if an invalid version was specified, `ok` otherwise.  
  `params = { "status": ok | invalid-version, "books": [book1, ..., book_n] }`
* **result.chapter-structure**:  
  Provides the chapter structure for a specified version of the Bible.  `status` is `invalid-version` if an invalid version was specified, `ok` otherwise.  
  `params = { "status": ok | invalid-version, "chapter-structure": [[book1, chapters1], ..., [book_n, chapters_n]] }`
* **result.all-presentations**:  
  Provides URLs for all presentations saved in `./presentations/`.  The URLs are given relative to the root directory of Malachi (i.e. `.`).  
  `params = { "urls": [url1, ..., url_n] }`
* **result.all-videos**:  
  Provides URLs for all videos saved in `./videos/`.  The URLs are given relative to the root directory of Malachi (i.e. `.`).  
  `params = { "urls": [url1, ..., url_n] }`
* **result.all-loops**:  
  Provides URLs for all loop videos saved in `./loops/`.  The URLs are given relative to the root directory of Malachi (i.e. `.`).  
  `params = { "urls": [url1, ..., url_n] }`
* **result.all-backgrounds**:  
  Provides URLs and dimensions for all backgrounds saved in `./backgrounds/`.  The URLs are given relative to the root directory of Malachi (i.e. `.`).  
  `params = { "bg_data": [ { "url": url1, "width": w1, "height": h1 }, ..., { "url": url_n, "width": w_n, "height": h_n } ] }`
* **result.all-services**:  
  Provides filenames for all services saved in `./services/`.  
  `params = { "filenames": [f1, ..., f_n] }`
* **result.capture-update**:  
  Provides the current screen capture image. `uri` is the base64 encoded URI of the image, which has width `w` and height `h`.  
  `params = { "capture_src": uri, "width": w, "height": h }`

### Triggers
* **trigger.play-video**:  
  Trigger for all media clients to play the current item, which is a video.  
  `params = {}`
* **trigger.pause-video**:  
  Trigger for all media clients to pause the current item, which is a video.  
  `params = {}`
* **trigger.stop-video**:  
  Trigger for all media clients to stop the current item, which is a video.  
  `params = {}`
* **trigger.seek-video**:  
  Trigger for all media clients to seek to `t` seconds into the current item, which is a video.  
  `params = { "seconds": t }`
* **trigger.start-countdown**:  
  Trigger for all media clients to display a countdown to the time `hr:min`.  
  `params = { "hr": hr, "min": min }`
* **trigger.clear-countdown**:  
  Trigger for all media clients to clear any running countdown.  
  `params = {}`
* **trigger.suspend-loop**:  
  Trigger for all media clients to suspend the active loop.  
  `params = {}`
* **trigger.restore-loop**:  
  Trigger for all media clients to restore the active loop.  
  `params = {}`

### Command responses
* **response.load-service**:  
  Response to `command.load-service`.  
  `params = { "status" : ok | unsaved-service | invalid-url | malformed-json | invalid-style, "details": text }`
* **response.add-bible-item**:  
  Response to `command.add-bible-item`.  
  `params = { "status": ok | invalid-version | invalid-verse, "details": text }`
* **response.add-song-item**:  
  Response to `command.add-song-item`.  
  `params = { "status": ok | invalid-song, "details": text }`
* **response.add-presentation**:  
  Response to `command.add-presentation`.  
  `params = { "status": ok | invalid-presentation, "details": text }`
* **response.add-video**:  
  Response to `command.add-video`.  
  `params = { "status": ok | invalid-video, "details": text }`
* **response.save-service**:  
  Response to `command.save-service` and `command.save-service-as`.   
  `params = { "status": ok | unspecified-service, "details": text }`
* **response.next-item**:  
  Response to `command.next-item`.  
  `params = { "status": ok | invalid-index, "details": text }`
* **response.previous-item**:  
  Response to `command.previous-item`.  
  `params = { "status": ok | invalid-index, "details": text }`
* **response.goto-item**:  
  Response to `command.goto-item`.  
  `params = { "status": ok | invalid-index, "details": text }`
* **response.set-display-state**:  
  Response to `command.set-display-state`.  
  `params = { "status": ok, "details": "" }`
* **response.new-service**:  
  Response to `command.new-service`.  
  `params = { "status": ok | unsaved-service, "details": "" }`
* **response.next-slide**:  
  Response to `command.next-slide`.  
  `params = { "status": ok | invalid-index | no-current-item, "details": text }`
* **response.previous-slide**:  
  Response to `command.previous-slide`.  
  `params = { "status": ok | invalid-index | no-current-item, "details": text }`
* **response.goto-slide**:  
  Response to `command.goto-slide`.  
  `params = { "status": ok | invalid-index | no-current-item, "details": text }`
* **response.move-item**:  
  Response to `command.move-item`.  
  `params = { "status": ok | invalid-index, "details": text }`
* **response.remove-item**:  
  Response to `command.remove-item`.  
  `params = { "status": ok | invalid-index, "details": text }`
* **response.edit-style-param**:  
  Response to `command.edit-style-param`.  
  `params = { "status": ok | invalid-param, "details": text }`
* **response.edit-style-params**:  
  Response to `command.edit-style-params`.  
  `params = { "status": ok | invalid-params, "details": text }`
* **response.create-song**:  
  Response to `command.create-song`.  
  `params = { "status": ok | invalid-field, "details": text }`
* **response.edit-song**:  
  Response to `command.edit-song`.  
  `params = { "status": ok | invalid-id | invalid-field | invalid-style, "details": text }`
* **response.play-video**:  
  Response to `command.play-video`.  
  `params = { "status": ok | invalid-item, "details": text }`
* **response.pause-video**:  
  Response to `command.pause-video`.  
  `params = { "status": ok | invalid-item, "details": text }`
* **response.stop-video**:  
  Response to `command.stop-video`.  
  `params = { "status": ok | invalid-item, "details": text }`
* **response.seek-video**:  
  Response to `command.seek-video`.  
  `params = { "status": ok | invalid-item | invalid-time, "details": text }`
* **response.restore-loop**:  
  Response to `command.restore-loop`.  
  `params = { "status": ok, "details": text }`
* **response.start-capture**:  
  Response to `command.start-capture`.  
  `params = { "status": ok, "details": text }`
* **response.stop-capture**:  
  Response to `command.stop-capture`.  
  `params = { "status": ok, "details": text }`
* **response.change-capture-monitor**:  
  Response to `command.change-capture-monitor`.  
  `params = { "status": ok, "details": text }`
* **response.change-capture-rate**:  
  Response to `command.change-capture-rate`.  
  `params = { "status": ok | invalid-rate, "details": text }`
* **response.unlock-socket**:  
  Response to `command.unlock-socket`.  
  `params = { "status": ok | unlock-error, "details": text }`
* **response.start-countdown**:  
  Response to `command.start-countdown`.  
  `params = { "status": ok | invalid-time, "details": text }`
* **response.clear-countdown**:  
  Response to `command.clear-countdown`.  
  `params = { "status": ok, "details": text }`
* **response.start-presentation**:  
  Response to `command.start-presentation`.  
  `params = { "status": ok | invalid-item, "details": text }`
* **response.stop-presentation**:  
  Response to `command.stop-presentation`.  
  `params = { "status": ok, "details": text }`
* **response.next-presentation-slide**:  
  Response to `command.next-presentation-slide`.  
  `params = { "status": ok, "details": text }`
* **response.prev-presentation-slide**:  
  Response to `command.prev-presentation-slide`.  
  `params = { "status": ok, "details": text }`
* **response.transpose-up**:  
  Response to `command.transpose-up`.  
  `params = { "status": ok | invalid-item, "details": text }`
* **response.transpose-down**:  
  Response to `command.transpose-down`.  
  `params = { "status": ok | invalid-item, "details": text }`
* **response.transpose-by**:  
  Response to `command.transpose-by`.  
  `params = { "status": ok | invalid-item, "details": text }`
* **response.set-loop**:  
  Response to `command.set-loop`.  
  `params = { "status": ok | invalid-url, "details": text }`
* **response.clear-loop**:  
  Response to `command.clear-loop`.  
  `params = { "status": ok, "details": text }`
* **response.change-bible-version**:  
  Response to `command.change-bible-version`.  
  `params = { "status": ok | invalid-item | invalid-verse, "details": text }`