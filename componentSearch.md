## Description
A search option enables users to find content they want to find.

Search is realized internally with [[Technologysolr]].

## Requirements fulfilled by this component
* Fans (Information retrieval, fans want to be able to get easy access to informations)
* Other Websites (recieve services from MetalCon)
* General User (search for people, bands, venues)
* Fans (get new music)
* Fans (beginner-friendly, new users want to be able to find other people they might know easily)

## Requirements for this component

Have a look at this UI mockup to get a basic understanding of requirements for the search component.

![UI mockup for search](mockups/search.png)

[Download Pencil Document](mockups/search.ep) | [Download SVG](mockups/search.svg) | [Download PNG](mockups/search.png)

* **Search**: Users need to be able to find search information relevant to their search query. Results must be *precise* (percentage of relevant documents returned) and *recall* (percentage of relevant sites returned out of all relevant sites in the system) should be big. Users should be able formulate complicated search queries (e.g. use AND/OR search, disallow certain phrases, etc.).
* **Spellchecking**: User entered queries should be spellchecked. If it is likely that the user misspelled his query, one alternative should be displayed.
* **Intern Search Results**: Search results need to be grouped in two categories. First: Metalcon internal search results. This is all data from metalcons database (Persons, Bands, Venues, etc.). These results need to be displayed in a format that is specific for their content type (e.g. for Persons show number of Friends that know them, for Records show number of Friends that have listened to it, etc.).
* **Extern Search Results**: The other category are results aggregated from Metalcons crawler of the metalweb.
* **Faceting**: Users need to be able to filter search results based on certain facet categories (Persons, Bands, Venues, Records, ...). Have a look at Facebook search with faceting at the left for an example of this.
* **Semantic display**: If a specific facet category is detected for a search result, semantic information from the metalcon database should be displayed. See Section "Semantic Information".
* **Language Detection**: The language of crawled websites should be deteced and probably displayed. Users should be able to select to display only certain languages. We probably want to boost german pages in these search results.
* **Highlighting**: When displaying search results, phrases the user explicitly queried need to be highlighted.
* **Paging** (not shown in mockup): Don't overwhelm users with search results. Search results need to be truncated after a certain amount (probably 10). Further batches need to be displayed if requested by the user.
* **AutoSuggestion** (not shown in mockup): When entering a search query automatic suggetions should be displayed to the user based on common words, popular queries, past queries, ...
* **AutoImLucky**: If we are pretty certain we know what the users wants, we should directly forward the user to a content page, instead of showing search results (e.g. When the user enters a band name "Ensiferum" we forward him directly to the "Ensiferum"-Metalcon-band-page instead of showing search results for the query "Ensiferum"). Facebook also does this. However there needs to be a mechanism for users to force search result display in case he doesn't want to get forwarded (in Facebook this is clicking the "magnifying glass" instead of just pressing "Enter").
* **API**: Search needs to accessable through a public API to extern web pages.

### additional thoughts
* **related queries**: formulating related queries? Google at least offers the: people also search for...
* **graph search**: facebook nowadays offers the possibility to search for friends who like and do ... (would this be interesting for us?)
* **personalization**: it should be possible for a user to full text search the content that he has created and it should also be possible for him to get results from his interests ranked higher.

## Semantic Information

Depending on what kind of facet category is detected, this semantic information should be displayed:

* Person: Common Friends
* Band: Discography, Current Label, Short Bio, Popular Songs
* Records: Band, Songs, Release Date
* Song: Band, Record
* Venue: Upcoming Events
* Event: Venue, Date

## Open Questions

* In order to display accompanying for search results (e.g. semantic information) we could put this information into Solr's database and have them returned with each search query. But it is probably going to be easier and more performant if we use our own datastore for this. What technology would be suitable here? A key/value store should suffice.
* Not yet clear were language detection will happen. Solr definitly supports it, but I don't know of the performance implications. Language detection should be possible by nutch it's probably a better idea to feed the detected language into Solr.

## Features

## Technologies

* [[technologySolr]]
* [[technologyNutch]]

## Responsible Developer

* Lukas