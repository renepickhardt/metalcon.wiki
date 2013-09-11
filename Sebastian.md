## Currently
working on image storage server (nearly completed) and the development of our global data model

### 11.09.13 - DONE
* finished tests for ISS
* did a code review of the ISS protocol part
* starting with the MSS API specification

### 12.09.13 - TODO
* code review together with Christian
* work on the MSS API specification / start with the MSS

## Future work

* music storage server when the current component is finished
* global data flow model when the current model is finished
* solve open bugs for the news stream server

## What I've done

* solved the "hanging response"-bug caused by a missuse of Tomcat Servlets and **not** by my virtual machine as I thought
* redefined the news stream server protocol (NSSP)
* refactored entirely the complete component to match the new protocol
 * JSON responses
 * removed nearly all exceptions from the Servlets using test-driven development
 * architecture improved (request/respond in each graph command)
 * several coding style improvements
* created the FormItemList extracting form items from multipart requests
* deployed the FormItemList to our Maven repository and requested central Maven repository synchronization

### Skills and technologies available/earned

* command pattern
* Neo4j
* Tomcat Servlets
* test-driven development
* testing with databases