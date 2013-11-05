## Requirement
As the deploying to the Maven Central Repository via Nexus Sonatype does not work as supposed to, we will use an own Maven repository hosted by our server.  
There will be no synchronization delay and no user ticket issues which are quite an improvement to Sonatype.

## Installation
There is **no** additional software required to host a Maven repository except an SSH server supporting SCP.

## Configuration
All users deploying to the server will need to set server IP and the password of the default SSH account in their Maven settings file.

There should be two different directories for snapshots and releases.

| Snapshots | Releases |
|-----------|----------|
| <SSH root>/metalcon-mvn/snapshots/ | <SSH root>/metalcon-mvn/releases/ |

These directories have to be set in each pom file of the projects depending on the hosted artifacts.