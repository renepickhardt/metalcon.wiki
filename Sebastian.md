## Currently
still working on components news stream server: get it ready for release 1.0

### Morning (21.08.13)

* created and tested the installation script for the server
* were not able to identify 2 failures in "mvn test" not occurring in Eclipse
* finally managed to buy my GamesCom tickets
* created my developer page

### Evening (21.08.13)

* try to get "mvn test" running
* open [Rene will help at lunch]
* (maybe start with the next component: messaging)

## Future work

* put the FormItemList in a separate project and git branch
* set up a Maven repository for the utilities our development team produces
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