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

Besides update the typical CRUD operations should be supported.
**Open Question:** is it really a good idea to work without Update if there are images associated with the items?

### Create
Two ways to creat data entries. One is for single entries (or rather small numbers sequentially)
* addItem (indexName,itemName,score)

The other one is for importing whole databases (so called "bulk import")
* How does Bulkimport look like (over http or over fileimport in certain directories)

### Retrieve
Since it might not always be useful (or needed) to transfer an image, there are two ways to request data. (transferring images is a bit more expensive, so it is efficient to not do this if the image is not used)

**Simple Request**
HTTP/1.0 GET somedomain/autosuggest/getsuggestions?q=”querystring”&indexName=”bandIndex”&numItems=7
Accept: text/x-json;

http://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html

**Response**
{suggestions: [item1, item2, item3,...], serverTime: “string in Microseconds”, }


**image Response**
{suggestions: [{name:item1, image:lkasjdfiojalsfnlsiafjlasldnf}, {name:item2, image:ioweurnjweuihsd, {name:item3, image:jnzsckhsdkfn},...], serverTime: “string in Microseconds”, }

**Request**
HTTP/1.0 GET somedomain/autosuggest/getserverinfo?

**Response**
{indexList: [{name:name1, size: int}, {name:name2, size: int},...]}


### Delete 

## Misc
```Metalica, kryptischerkey1, 8
Ensiferum, kryptischerkey2, 4```

ls:
```kryptischerkey1.png
kryptischerkey2.png

HashMap<String, String> images = new HashMap<String,String>();
images.put(kyrptischerkey1,File(kryptischerkey1.png).seriliaze());```