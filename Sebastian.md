## Currently
still working on components news stream server: get it ready for release 1.0  
prepare to start with new components (APIs only, at first)

### Morning (26.08.13) - DONE

* figured out how to deploy to our Maven repository
* staged form item list (release)
* created a guide how to deploy to our Maven repository

### Evening (26.08.13) - TODO

* show API video
* refactor Graphity to solve (invalid parameters bug)[https://github.com/renepickhardt/metalcon/issues/5] and make it exportable to a JAR file having one API (used via HTTP/JAR)

## Future work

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