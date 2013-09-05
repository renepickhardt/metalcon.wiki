This component serves as a data store to provide content that will be edited rarely

## TODOs
* rating for entities (connection to like button)
* reporting of entities

## Requirements
+ [Band] Sell products by providing a hyperlink to a shop
+ [Fan] Express yourself by static content items on your profile page
+ [Fan] Purchase Merchandise (with a given shop from a band)

## Features

## Technologies

## API

* [Read](#api-read)
* [Create] (#api-create)
* [Update] (#api-update)
* [Delete] (#api-delete)

### <a id="api-read"></a>Read

SDD delivers data for a specific Entity-ID. Data can be requested by a GET-Request:

| Parameter Name | Type | Default | Description |
| -------------- | ---- | ------- | ----------- |
| id | Entity-ID | | The ID to return data for. |
| detail | Enum | | Determines what type of information should be returned. See the following table for a list of possibilities. |

Values for field `detail`:

| detail | Description |
| ------ | ----------- |
| symbol | Icon + Text. |
| line | Like symbol with a few additional information not exceeding one line. |
| paragraph | Like paragraph with information around the length of a paragraph (3-4 lines). |
| profile | Full page display. |
| tooltip | For tooltip display at mouseover. |
| search_entry | One entry in returned search results. |
| search_detailed | Big "semantic display" at the search side. |

The format of the response is highly dependent on the type of entity requested. The response is always in JSON though. It looks like this:

    {
        "request": {
            "id": "a67cc250-13d6-11e3-8ffd-0800200c9a66",
            "detail": "profile"
        },
        "type": "band",
        "entity": ...
    }

Explanation of this response:

| Field name | Type | Description |
| ---------- | ---- | ----------- |
| request | Object | Mirrors the request the server recieved. |
| type | Enum | Stores what type the entity requested is. |
| entity | Object | This depends strongly on the `detail`-Request-Parameter and the entity type, see the sections following this for more information. |

Use the following table for easier navigation:

| type/detail | person | band | record | song | genre | city | venue | event |
| :---------: | ------ | ---- | ------ | ---- | ----- | ---- | ----- | ----- |
| **symbol** | [person/symbol](#person-symbol) | [band/symbol](#band-symbol) | [record/symbol](#record-symbol) | [song/symbol](#song-symbol) | [genre/symbol](#genre-symbol) | [city/symbol](#city-symbol) | [venue/symbol](#venue-symbol) | [event/symbol](#event-symbol) |
| **line** | [person/line](#person-line) | [band/line](#band-line) | [record/line](#record-line) | [song/line](#song-line) | [genre/line](#genre-line) | [city/line](#city-line) | [venue/line](#venue-line) | [event/line](#event-line) |
| **paragraph** | [person/paragraph](#person-paragraph) | [band/paragraph](#band-paragraph) | [record/paragraph](#record-paragraph) |[song/paragraph](#song-paragraph) | [genre/paragraph](#genre-paragraph) | [city/paragraph](#city-paragraph) | [venue/paragraph](#venue-paragraph) | [event/paragraph](#event-paragraph) |
| **profile** | [person/profile](#person-profile) | [band/profile](#band-profile) | [record/profile](#record-profile) |[song/profile](#song-profile) | [genre/profile](#genre-profile) | [city/profile](#city-profile) | [venue/profile](#venue-profile) | [event/profile](#event-profile) |
| **tooltip** | [person/tooltip](#person-tooltip) | [band/tooltip](#band-tooltip) | [record/tooltip](#record-tooltip) |[song/tooltip](#song-tooltip) | [genre/tooltip](#genre-tooltip) | [city/tooltip](#city-tooltip) | [venue/tooltip](#venue-tooltip) | [event/tooltip](#event-tooltip) |
| **search_entry** | [person/search_entry](#person-search_entry) | [band/search_entry](#band-search_entry) | [record/search_entry](#record-search_entry) |[song/search_entry](#song-search_entry) | [genre/search_entry](#genre-search_entry) | [city/search_entry](#city-search_entry) | [venue/search_entry](#venue-search_entry) | [event/search_entry](#event-search_entry) |
| **search_detailed** | [person/search_detailed](#person-search_detailed) | [band/search_detailed](#band-search_detailed) | [record/search_detailed](#record-search_detailed) |[song/search_detailed](#song-search_detailed) | [genre/search_detailed](#genre-search_detailed) | [city/search_detailed](#city-search_detailed) | [venue/search_detailed](#venue-search_detailed) | [event/search_detailed](#event-search_detailed) |

#### type="person"

##### <a id="person-symbol"></a>detail="symbol"

    {
        "id": "22344d66-004a-4e1e-a7ef-2c37c82d777c",
        "name": "Schmelzeisen",
        "firstname": "Lukas",
        "url": "/user/Lukas+Schmelzeisen"
    }

##### <a id="person-line"></a>detail="line"

    {
        "id": "22344d66-004a-4e1e-a7ef-2c37c82d777c",
        "name": "Schmelzeisen",
        "firstname": "Lukas",
        "url": "/user/Lukas+Schmelzeisen",
        "city": like type="city" detail="symbol",
        "birthday": "1993-01-14"
    }

##### <a id="person-paragraph"></a>detail="paragraph"

    {
        "id": "22344d66-004a-4e1e-a7ef-2c37c82d777c",
        "name": "Schmelzeisen",
        "firstname": "Lukas",
        "url": "/user/Lukas+Schmelzeisen",
        "city": like type="city" detail="symbol",
        "birthday": "1993-01-14",
        "genres": [
            like type="genre" detail="symbol",
            ...
        ],
        "bands": [
            like type="bands" detail="symbol",
            ...
        ]
    }

##### <a id="person-profile"></a>detail="profile"

    TODO

##### <a id="person-tooltip"></a>detail="tooltip"

    TODO

##### <a id="person-search_entry"></a>detail="search_entry"

    TODO

##### <a id="person-search_detailed"></a>detail="search_detailed"

    TODO

#### type="band"

##### <a id="band-symbol"></a>detail="symbol"

    {
        "id": "50a97f86-b1ef-40ed-8a2f-dcf5043bbea1",
        "name": "Ensiferum",
        "url": "/music/Ensiferum"
    }

##### <a id="band-line"></a>detail="line"

    {
        "id": "50a97f86-b1ef-40ed-8a2f-dcf5043bbea1",
        "name": "Ensiferum",
        "url": "/music/Ensiferum",
        "foundation": "1995",
        "genre": like type="genre" detail="symbol"
    }

##### <a id="band-paragraph"></a>detail="paragraph"

    TODO

##### <a id="band-profile"></a>detail="profile"

    TODO

##### <a id="band-tooltip"></a>detail="tooltip"

    TODO

##### <a id="band-search_entry"></a>detail="search_entry"

    {
        "id": "50a97f86-b1ef-40ed-8a2f-dcf5043bbea1",
        "name": "Ensiferum",
        "url": "/muic/Ensiferum",
        "foundation": "1995",
        "city": like type="city" detail="symbol",
        "genre": [
            like type="genre" detail="symbol",
            ...
        ],
        "records: [
            like type="record" detail="symbol",
            ...
        ]
    }

##### <a id="band-search_detailed"></a>detail="search_detailed"

    {
        "id": "50a97f86-b1ef-40ed-8a2f-dcf5043bbea1",
        "name": "Ensiferum",
        "url": "/muic/Ensiferum",
        "foudation": "1995",
        "city": like type="city" detail="symbol",
        "webpage": like type="webpage" detail="symbol"
        "genre": [
            like type="genre" detail="symbol",
            ...
        ],
        "bio": "Ensiferum (lat. 'schwerttragend') ist eine finnische Metal-Band ..."
        "members": [
            like type="person" detail="symbol",
            ...
        ],
        "records": [
            like type="record" detail="paragaph",
            ...
        ],
        "songs": [
            like type="song" detail="line",
            ...
        ]
    }

#### type="record"

##### <a id="record-symbol"></a>detail="symbol"

    {
        "id": "8156e753-4706-4611-848b-761d3ea1ddd6",
        "name": "Victory Songs",
        "url": "/record/Victory+Songs",
    }

##### <a id="record-line"></a>detail="line"

    {
        "id": "8156e753-4706-4611-848b-761d3ea1ddd6",
        "name": "Victory Songs",
        "url": "/record/Victory+Songs",
        "release": "2007-03-28"
    }

##### <a id="record-paragraph"></a>detail="paragraph"

    TODO

##### <a id="record-profile"></a>detail="profile"

    TODO

##### <a id="record-tooltip"></a>detail="tooltip"

    TODO

##### <a id="record-search_entry"></a>detail="search_entry"

    TODO

##### <a id="record-search_detailed"></a>detail="search_detailed"

    TODO

#### type="song"

##### <a id="song-symbol"></a>detail="symbol"

    {
        "id": "24868dd2-9a0e-4be4-8bb3-67ce916ba44c",
        "name": "Lai Lai Hei",
        "url": "/song/Lai+Lai+Hei"
    }

##### <a id="song-line"></a>detail="line"

    {
        "id": "24868dd2-9a0e-4be4-8bb3-67ce916ba44c",
        "name": "Lai Lai Hei",
        "url": "/song/Lai+Lai+Hei",
        "length": "7:16",
        "record": like type="record" detail="symbol"
    }
##### <a id="song-paragraph"></a>detail="paragraph"

    TODO

##### <a id="song-profile"></a>detail="profile"

    TODO

##### <a id="song-tooltip"></a>detail="tooltip"

    TODO

##### <a id="song-search_entry"></a>detail="search_entry"

    TODO

##### <a id="song-search_detailed"></a>detail="search_detailed"

    TODO

#### type="genre"

##### <a id="genre-symbol"></a>detail="symbol"

    {
        "id": "526179b7-46bf-42c1-8e46-7fbb50dedcf3",
        "name": "Pagan Metal",
        "genre": "/genre/Pagan+Metal"
    }

##### <a id="genre-line"></a>detail="line"

    TODO

##### <a id="genre-paragraph"></a>detail="paragraph"

    TODO

##### <a id="genre-profile"></a>detail="profile"

    TODO

##### <a id="genre-tooltip"></a>detail="tooltip"

    TODO

##### <a id="genre-search_entry"></a>detail="search_entry"

    TODO

##### <a id="genre-search_detailed"></a>detail="search_detailed"

    TODO

#### type="city"

##### <a id="city-symbol"></a>detail="symbol"

    {
        "id": "234ea28f-8d7b-4eca-8525-ce486180350b",
        "name": "Helsinki",
        "url": "/city/helsinki"
    }

##### <a id="city-line"></a>detail="line"

    {
        "id": "234ea28f-8d7b-4eca-8525-ce486180350b",
        "name": "Helsinki",
        "url": "/city/helsinki",
        "country": "Finnland"
    }

##### <a id="city-paragraph"></a>detail="paragraph"

    TODO

##### <a id="city-profile"></a>detail="profile"

    TODO

##### <a id="city-tooltip"></a>detail="tooltip"

    TODO

##### <a id="city-search_entry"></a>detail="search_entry"

    TODO

##### <a id="city-search_detailed"></a>detail="search_detailed"

    TODO

#### type="venue"

##### <a id="venue-symbol"></a>detail="symbol"

    {
        "id": "f2bdf428-0128-4c07-9c03-366c5a3fa288",
        "name": "Druckluftkammer",
        "url": "/venue/druckluftkammer"
    }

##### <a id="venue-line"></a>detail="line"

    {
        "id": "f2bdf428-0128-4c07-9c03-366c5a3fa288",
        "name": "Druckluftkammer",
        "url": "/venue/druckluftkammer",
        "city": like type="city" detail="symbol"
    }

##### <a id="venue-paragraph"></a>detail="paragraph"

    TODO

##### <a id="venue-profile"></a>detail="profile"

    TODO

##### <a id="venue-tooltip"></a>detail="tooltip"

    TODO

##### <a id="venue-search_entry"></a>detail="search_entry"

    TODO

##### <a id="venue-search_detailed"></a>detail="search_detailed"

    TODO

#### type="event"

##### <a id="event-symbol"></a>detail="symbol"

    {
        "id": "6a7653d1-c277-48f2-80d9-87f1d7e21eb2",
        "name": "Metalfest Loreley",
        "url": "/event/metalfest"
    }

##### <a id="event-line"></a>detail="line"

    {
        "id": "6a7653d1-c277-48f2-80d9-87f1d7e21eb2",
        "name": "Metalfest Loreley",
        "url": "/event/metalfest",
        "venue": like type="venue" detail="symbol"
    }

##### <a id="event-paragraph"></a>detail="paragraph"This depen

    TODO

##### <a id="event-profile"></a>detail="profile"

    TODO

##### <a id="event-tooltip"></a>detail="tooltip"

    TODO

##### <a id="event-search_entry"></a>detail="search_entry"

    TODO

##### <a id="event-search_detailed"></a>detail="search_detailed"

    TODO

### <a id="api-create"></a>Create

New Entities can be created by sending a Create-Request are sent via POST.

| Parameter Name | Type | Description |
| -------------- | ---- | ----------- |
| id | Entity-ID | The ID for the new Entity. |
| type | Enum | The type for the new Entity can be either: `person`, `band`, `record`, `song`, `genre`, `city`, `venue`, `event`. |

Remaining fields depend on the `type` specified.

#### type="person"

| Parameter Name | Type | Description |
| -------------- | ---- | ----------- |
| name | String | The person's surname. |
| firstname | String | The person's first name. |
| birthday | Date | The person's birthday. |
| profile | String | A string displayed in the person's profile. |

#### type="band"

| Parameter Name | Type | Description |
| -------------- | ---- | ----------- |
| name | String | The band's name. |
| foundation | Date | The official band foundation date. |
| city | City-ID | The city the band was formed in / is currently located in. |
| members | Person-ID[] | Comma separated list of Person-IDs of the members in the band. |
| genres | Genre-ID[] | Comma separated list of Genre-IDs of the genres the band plays. |
| bio | String | The biography of the band to be displayed in the profile |

#### type="record"

| Parameter Name | Type | Description |
| -------------- | ---- | ----------- |
| name | String | The record's name. |
| band | Band-ID[] | Comma separated list of Band-IDs of the bands that released this record. |
| release | Date | The date the record was released. |

#### type="song"

| Parameter Name | Type | Description |
| -------------- | ---- | ----------- |
| name | String | The song's name. |
| file | File? | TODO |
| length | Integers | Length of the song in seconds. |
| records | Records-ID[] | Comma separated list of Record-IDs of the records that contained this song. |
| bands | Bands-ID[] | Comma separated list of Band-IDs that participated in the songs creation. |

#### type="genre"

| Parameter Name | Type | Description |
| -------------- | ---- | ----------- |
| name | String | The genre's name. |
| description | String | Description of the genre. |

#### type="city"

| Parameter Name | Type | Description |
| -------------- | ---- | ----------- |
| name | String | The city's name. |
| position | Position? | TODO |

#### type="venue"

| Parameter Name | Type | Description |
| -------------- | ---- | ----------- |
| name | String | The venue's name. |
| position | Position? | TODO |
| city | City-ID | The City-ID of the city the band is located in. |

#### type="event"

| Parameter Name | Type | Description |
| -------------- | ---- | ----------- |
| name | String | The event's name. |
| venue | Venue-ID | The Venue-ID of the venue the event is held at. |
| bands | Band-ID[] | Comma separated list of Band-IDs of the bands playing at this event. |

### <a id="api-update"></a>Update

### <a id="api-delete"></a>Delete

## Open Questions

* Images?
* Is SDD enough? Suppose we need a list of all citys in the database (for example this might be needed for autocompletion when the user selects his home city). Can and should SDD be able to do this?
* How do URLs work? Do we just assign a unique string identifier?
* For example a city has a list of all bands in it. Realistically we want that sorted by rating. Which components are responsible?
* Format for profile/bio/description? Maybe Markdown? Or Wiki-Style?
* [[componentSearch]] usually doesn't want to show band biographies. However if a keyword of the seach query would match on the band bio, it would then be nice to display a highlighted snippet of the bio. However if SDD doesn't returned bios because most of the time they aren't needed, Search can't do highlighting, requiring SDD to do it. Should highlighting be part of SDD?
* What happens when a Entity (for example a Band) is deleted? Do we delete all relating Entities (Songs) or do we keep them? Do we delete at all or just mark as no longer visible?

## Responsible Developers
* [[Lukas]]
