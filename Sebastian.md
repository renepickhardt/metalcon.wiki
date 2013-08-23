## Currently
still working on components news stream server: get it ready for release 1.0  
prepare to start with new components (APIs only, at first)

### Morning (23.08.13)

* header access control editable by config
* extend install script by maven commands
* publish utility JAR file to public repository/set up an own maven server; publish JavaDoc
* switch respository for Graphity + evaluation
* show API video

### Evening (23.08.13)

* design ~2 APIs together with [Christian](Christian)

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

### Skills and technologies available/earned

* command pattern
* Neo4j
* Tomcat Servlets
* test-driven development
* testing with databases