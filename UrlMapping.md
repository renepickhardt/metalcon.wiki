## Topics to decide

* For MUID-URL is the name part relevant? For example, let `6A528729A275B50B0DB3` be the MUID for Entity `Ensiferum`. Then `/music/Ensiferum-6A528729A275B50B0DB3` is a valid URL. But should `/music/Ensfrm-6A528729A275B50B0DB3` also redirect to the ensiferum entity page?
  * `+` Easy system to keep URLs valid for entities that changed names. (Would also be possible to create redirect list).
  * `+` Typos still locate correct URL (but how high is the chance that you type a MUID URL by hand, and mistype the name part but not the MUID?).
  * `-` Makes slander possible, e.g. `/music/Fascist-Band-6A528729A275B50B0DB3` would also redirect to ensiferum.
* Do specific but lengthy URLs redirect to shorter ones if available? For example, does `/music/Ensiferum-6A528729A275B50B0DB3` redirect to `/music/Ensiferum` because both reference the same entity? Or do both URLs just return the same content? Is it a permanent redirect (HTTP 301) or a temporary (HTTP 302)?

## Concepts

* Capitalization is relevant. Wrongly capitalized URLs *redirect* to the correct ones. e.g. `ensiferum` redirects to `Ensiferum`.

* Spaces in URLs are replaced by hyphens (`-`). Multiple spaces are trimmed to one. URLs with spaces *redirect* to ones with hyphens. e.g. `Victory Songs` redirects to `Victory-Songs`.

* Non letter characters (e.g. `!` or `#`, but not `ä`) are removed, and replaced by hyphens in case they seperate words. e.g. `Weckt die Toten!` is `Weckt-die-Toten`, `Track#18` is `Track-18`, and `Fragments - A Mythological Excavation` is `Fragments-A-Mythological-Excavation`.

* For many mappings that contain a [[MUID]], there also exists a mapping without a MUID. In case of name clahes policy is that the URL that was first created continues to *mirror* to the entity. The other entity will only be available by MUID-URLs. (Note: for some entity types other name clashing options are available, for example release years for records).

* Links on the web site will always link to the shortest unique URL available for an entity.

## Entities

### User

* `/user/<FirstName>-<LastName` (e.g. `/user/Lukas-Schmelzeisen`)

### Band

* `/music/<BandName>` (e.g. `/music/Ensiferum`)

### Record

* `/music/<BandMapping>/<RecordName>` (e.g. `/music/Ensiferum/Victory-Songs`)

* `/music/<BandMapping>/<RecordReleaseYear>-<RecordName>` (e.g. `/music/Ensiferum/2007-Victory-Songs`)

### Tracks

* `/music/<BandMapping>/<RecordMapping>/<TrackName>` (e.g. `/music/Ensiferum/Victory-Songs/One-More-Magic-Potion`)

### City

* `/city/<CityName>` (e.g. `/city/Koblenz`)

### Venue

* `/venue/<VenueName>` (e.g. `/venue/Druckluftkammer`)

* `/venue/<VenueName>-<CityName>` (e.g. `/venue/Druckluftkammer-Koblenz`)

  Additional mapping for name clashes.

### Event

* `/event/<EventName>` (e.g. `/event/Wacken`)

* `/event/<FirstEventDay>-<EventName>` (e.g. `/event/2014-07-31-Wacken`)

  In case there already exists a date for an event, this mapping is additonally available to avoid name clashes.

### Genre

* `/genre/<GenreName` (e.g. `/genre/Black-Metal`)

### Instrument

* `/instrument/<InstrumentName>` (e.g. `/instrument/Guitar`)

### Tour

* `/tour/<TourName>` (e.g. `/tour/Heidenfest`)

* `/tour/<TourYear>-<TourName>` (e.g. `/tour/2013-Heidenfest`)

  In case there already exists a tour year, this mapping is additonally available to avoid name clashes.

### Annotations

* In case of name clashes the `<EntityName>` will be appended with `-<EntityMuid>`. for more information. e.g. `/event/Wacken-6A528729A275B50B0DB3`. This option is not available for the additional options to resolve name clashes. So `/event/2014-07-31-Wacken-6A528729A275B50B0DB3` does not exist. See "Concepts" 

* For cases where one Band can't be picked as the major contributor/releasor of a record (e.g. split cds) the BandName becomes an underscore (`_`). URLs with contributing Bands *redirect* to this one. e.g. `/music/Helrunar/Fragments-A-Mythological-Excavation` redirects to `/music/_/Fragments-A-Mythological-Excavation`. Same goes for tracks. So there exists:

  * `/music/_/<RecordName>`
  * `/music/_/<RecordName>/<TrackName>`
  * `/music/<BandName>/_/<TrackName>`
  * `/music/_/_/<TrackName>`

## Tabs

Tab URL mappings are appended to Entity url mappings. e.g. `/music/Ensiferum/Newsfeed`.

Todo.

## Navigation

Todo.

## Preferences

Todo.