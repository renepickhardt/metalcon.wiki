## Getting started

Install tomcat.

Open your `tomcat-users.xml` (on my system it lives under `/etc/tomcat/tomcat-users.xml`. Make sure you define the role `manager-script` and that you have a user that has it:

    <role rolename="manager-script"/>
    <user username="tomcat" password="tomcat" roles="manager-script"/>

Open your maven settings file `settings.xml` (on my system it lives under `~/.m2/settings.xml`. Under the `<servers>` tag define the following:

    <server>
      <id>tomcat-server</id>
      <username>your tomcat user</username>
      <password>your tomcat password</password>
    </server>

Get the middleware code:

    git clone https://github.com/renepickhardt/metalcon.git
    git checkout feature/middleware
    cd middleware

You can deploy the middleware to tomcat (make sure its running!) like this:

    mvn tomcat7:deploy

The middleware is now accessible under [[http://localhost:8080/middleware/]].

Note: this only works if the middleware is not deployed already. If it already is use `mvn tomcat7:redeploy`.

You can also start the middleware in a separate jetty instance using:

    mvn jetty:run

The middleware is now accessible under [[http://localhost:8000/]].