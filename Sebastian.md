## Currently
still working on components news stream server: get it ready for release 1.0  
prepare to start with new components (APIs only, at first)

### Morning (27.08.13) - DONE

* configured Ubuntu on laptop rather than VM
* created image server project using git flow
* installed and started Graphity on Tobi's machine

### Evening (27.08.13) - TODO

* create API specification for image server with Christian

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