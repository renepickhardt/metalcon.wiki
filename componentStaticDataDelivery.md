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

### Read

SDD delivers data for a specific Entity-ID. Data can be requested by a GET-Request:

| Parameter Name | Type | Default| Description |
| -------------- | ---- | ------ | ----------- |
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

| type/detail | Band | Record | Song | Town |
| :---------: | ---- | ------ | ---- | ---- |
| **symbol** | [band/symbol](#band-symbol) | [record/symbol](#record-symbol) | TODO | TODO |
| **line** | [band/line](#band-line) | [record/symbol](#record-line) | TODO | TODO |
| **paragraph** | [band/paragraph](#band-paragraph) | [record/symbol](#record-paragraph) | TODO | TODO |
| **profile** | [band/profile](#band-profile) | [record/symbol](#record-profile) | TODO | TODO |
| **tooltip** |  [band/tooltip](#band-tooltip) | [record/symbol](#record-tooltip) | TODO | TODO |
| **search_entry** | [band/search_entry](#band-search_entry) | [record/symbol](#record-search_entry) | TODO | TODO |
| **search_detailed** | [band/search_detailed](#band-search_detailed) | [record/symbol](#record-seach_detailed) | TODO | TODO |

#### type="band"

##### <a id="band-symbol"></a>detail="symbol"

    {
        "name": "Ensiferum",
        "url": "/music/Ensiferum"
    }

##### <a id="band-line"></a>detail="line"

    TODO

##### <a id="band-paragraph"></a>detail="paragraph"

    TODO

##### <a id="band-profile"></a>detail="profile"

    TODO

##### <a id="band-tooltip"></a>detail="tooltip"

    TODO

##### <a id="band-search_entry"></a>detail="search_entry"

    {
        "name": "Ensiferum",
        "url": "/muic/Ensiferum",
        "foudation": "1995",
        "town": like type="town" detail="symbol",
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
        "name": "Ensiferum",
        "url": "/muic/Ensiferum",
        "foudation": "1995",
        "town": like type="town" detail="symbol",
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

##### detail="symbol"

    {
        "name": "Victory Songs",
        "url": "/record/Victory+Songs",
    }

##### <a id="band-line"></a>detail="line"

    TODO

##### <a id="band-paragraph"></a>detail="paragraph"

    TODO

##### <a id="band-profile"></a>detail="profile"

    TODO

##### <a id="band-tooltip"></a>detail="tooltip"

    TODO

##### <a id="band-search_entry"></a>detail="search_entry"

    TODO

##### <a id="band-search_detailed"></a>detail="search_detailed"

    TODO

##### type="song"

TODO

#### type="town"

##### detail="symbol"

    {
        "name": "Helsinki",
        "url": "/town/helsinki"
    }

## Open Questions

* Images?
* [[componentSearch]] usually doesn't want to show band biographies. However if a keyword of the seach query would match on the band bio, it would then be nice to display a highlighted snippet of the bio. However if SDD doesn't returned bios because most of the time they aren't needed, Search can't do highlighting, requiring SDD to do it. Should highlighting be part of SDD?

## Responsible Developers
* Lukas
