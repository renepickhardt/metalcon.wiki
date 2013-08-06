## Protocol for the auto complete Server

Besides update the typical CRUD operations should be supported.

### Create
* addItem (indexName,itemName,score)
* How does Bulkimport look like (over http or over fileimport in certain directories)

### Retrieve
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