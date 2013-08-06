## Description

The auto suggestion server provides another requesting component with search results, ordered by a semantic priority. The idea is, that when the user starts typing in some kind of search interface, he can already see search results. Since unfinished words only give a vague description of what he/she intends to find, the sorting to priority massively increases the probability of a direct hit.

## Requirements

* The server must react without noticeable delay
* Different contexts should be treated individually
 * e.g. a search bar in venues should suggest venues as results and not just anything that matches the letters
* Images should be included to the results
 * small file size suffices (few kb)
* [Developers] The API and protocols should be re-usable in other plattforms

## Protocol for the auto suggestion Server

The typical CRUD operations should be supported.

### Create
Two ways to creat data entries. One is for single entries (or rather small numbers sequentially)

```
HTTP/1.0 POST somedomain/autosuggest/addentry
Accept: image/jpeg
Content-type: application/x-www-form-urlencoded
```
**Open Question:** I assume servers can refuse a request, if length is greater than a threshold. Is there an error code for that?

**Open Question:** Are the images supposed to be small enough right away or should the server provide some kind of resizing function? (I personally prefer the first option, as it is more lightweight, but I want to be sure.)


The other one is for importing whole databases (so called "bulk import"). This one expects a perfectly prepared JSON-file. Also, there needs to communicated, in which context this data belongs, so it can either be appended or, in case a context of the given name does not already exist, a new context index will be created accordingly.

```
HTTP/1.0 POST somedomain/autosuggest/addbulk
Accept: text/x-json
Content-type: application/x-www-form-urlencoded
```

### Retrieve
Since it might not always be useful (or needed) to transfer an image, there are two ways to request data. (transferring images is a bit more expensive, so it is efficient to not do this if the image is of no use). The returned data is always in [JSON](https://de.wikipedia.org/wiki/JSON) format.

**Simple Request**

```
HTTP/1.0 GET somedomain/autosuggest/getsuggestions?q=”querystring”&indexName=”bandIndex”&numItems=7
Accept: text/x-json;
```

Why HTTP 1.0 and not 1.1?

* There seems to be no feature of 1.1 which would improve anything, so backwards compatibility and easier implementation is reasonable.

http://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html


**Response**

```
{suggestions: [item1, item2, item3,...], serverTime: “string in Microseconds”, }
```

**image request**

```
HTTP/1.0 GET somedomain/autosuggest/getsuggestionswithimages?q=”querystring”&indexName=”bandIndex”&numItems=7
Accept: text/x-json;
```

_TODO: better name for the URL_

**image Response**

```
{suggestions: [{name:item1, image:lkasjdfiojalsfnlsiafjlasldnf}, {name:item2, image:ioweurnjweuihsd, {name:item3, image:jnzsckhsdkfn},...], serverTime: “string in Microseconds”, }
```

The image binary data is treated as if it was a string in JSON. The image is reconstructed client-side. Since binary image data is not made to be viewed as text, the actual JSON seemingly contains garbage as image-attribute.

**Meta Request**

```
HTTP/1.0 GET somedomain/autosuggest/getserverinfo?
```

This request calls for data concerning the names of available index lists and the amounts of entries each one has. This data can be used for example to find out which contexts suggestions are available for and if they are populated well enough to be used. 

**Response**

```
{indexList: [{name:name1, size: int}, {name:name2, size: int},...]}
```

### Update

The update request is very similar to the one for create. The transmitted image is supposed to replace the existing one. Same for the priority. IndexListName and querystring also has to be transmitted, so the server knows which entry is the one to be updated.

```
HTTP/1.0 POST somedomain/autosuggest/updateentry
Accept: image/jpeg
Content-type: application/x-www-form-urlencoded
```

**Open Question:** What is a good Error code if the call does not lead to an existing entry?

### Delete 
The only unique identifier for entries are the indexNames. Thus a Delete call needs only this parameter

```
HTTP/1.0 GET somedomain/autosuggest/deletesuggestion?q=”querystring”
```

_Note: There is no check against unintentional deletion intended at this point._
## Misc

In order to keep an efficient data structure, the images can be stored apart from their index entry. If an certain index is requested, the image belonging to it must be found quickly so a hash map is necessary to speed up this search process.

This means every entry consists not only of name and priority but also the hash for the image.

e.g.:
```
Metallica, hashkey1, 8
Ensiferum, hashkey2, 4
```