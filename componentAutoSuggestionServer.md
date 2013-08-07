## Description

The AutoSuggestionServer provides a REST-Api such that users or other services can request search Strings. This is used to support users for entering search queries correctly.
The AutoSuggestionServer provides suggestions of a search string given a prefix in a ranked order. The ranking of search terms has to be provided to the server. 
The server's task is only to provide suggestions as well as images together with the suggestions to the user as fast as possible.

## Requirements

### current Requirements
* The server must be able to handle more than a million Strings for Suggestions
* The server time for suggestions must be less than 1 Millisecond (such that 1000 concurrent users can use the server)
* Different contexts should be treated individually
 * e.g. a search bar in venues should suggest venues as results and not just anything that matches the letters
 * the server should be highly configurable to individual suggest indices
* Images should be included to the results
 * small file size suffices (few kb)
* [Developers] The API and protocols should be re-usable in other plattforms
* The api must be usable by anybody who is authentificated
* The suggestions should include global keys of metalcon entities where applicable
* The server should be able to make its data persistent
* There should be a way to configure the server
** max allowed image size
** allowed image geometry (exact pixel size or aspect ratio) 
* The server should avoid key/name duplicates
** name duplicates can be allowed if unique keys identify each entry


* [University] the server should be able to log if suggestions are accepted by a user (is this really a requirement of the suggest server or of the logging component?)

### Future Requirements
* what about concatenating search strings and suggestions

## Protocol for the auto suggestion Server

The typical CRUD operations should be supported.

### Create
Two ways to creat data entries. One is for single entries (or rather small numbers sequentially)

```
HTTP/1.0 POST somedomain/autosuggest/addentry
Accept: image/jpeg
Content-type: application/x-www-form-urlencoded
```
**comment**: with this request you didn't tell me anything about the properties of the entry (just the image in the POST request) what about SuggestString, key, and relevance score and IndexName? 

**Open Question:** I assume servers can refuse a request, if length is greater than a threshold. Is there an error code for that?

**Answer:**: we should define exactly this in our protocol. I would suggest that images have to be less than a few hundred bytes otherwise the image will be rejected (with error message)

**Open Question:** Are the images supposed to be small enough right away or should the server provide some kind of resizing function? (I personally prefer the first option, as it is more lightweight, but I want to be sure.)

**Answer:** I also prefer the first option. As already stated the image size (in bytes) and maybe also the accepted format (jpg, png,...) and the geometry e.g. (64x64 px) has to be defined in the protocol or has to be configurable by the server via a config file

The other one is for importing whole databases (so called "bulk import"). This one expects a perfectly prepared JSON-file. Also, there needs to communicated, in which context this data belongs, so it can either be appended or, in case a context of the given name does not already exist, a new context index will be created accordingly.

**comment**: What is a **perfectly prepared JSON-file** (I am also not to found of making bulk import via JSON. most JSON parsers don't work well if the JSON becomes large and bulk import is usually meant for large files.)

```
HTTP/1.0 POST somedomain/autosuggest/addbulk
Accept: text/x-json
Content-type: application/x-www-form-urlencoded
```

### Retrieve
Since it might not always be useful (or needed) to transfer an image, there are two ways to request data. The returned data is always in [JSON](https://de.wikipedia.org/wiki/JSON) format.

Requests are made with HTTP 1.0 since seems to be no feature of 1.1 which would improve anything, so backwards compatibility and easier implementation is reasonable. http://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html

**Simple Request**

```
HTTP/1.0 GET somedomain/autosuggest/getsuggestions?q=”&indexName=&numItems=
Accept: text/x-json;
```
The request has the following three parameters:
* q: the prefix of a string that should match all the suggested items
* indexName: A string with the identifier of the index that should be used. **Comment**: What happens if the indexName is not provided or does not exist at the server? Do we return an error message in JSON or do we just use a general index? If so do we provide additional information in the JSON that we did so?
* numItems: the default value will be 7 and we can only set values between 1 and 7. **Comment**: If another value is chosen do we just set 7 or do we send an error?

**Response**

**comment** The follwong would be an example request but we need response specifics like the request
```
{suggestions: [item1, item2, item3,...], serverTime: “string in Microseconds”, }
```

**image request**

```
HTTP/1.0 GET somedomain/autosuggest/getsuggestionswithimages?q=”querystring”&indexName=”bandIndex”&numItems=7
Accept: text/x-json;
```

**Comment** specify as detailed as the simple request. also the answer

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