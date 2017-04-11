## Database
1. If necessary, install PostgreSQL.\
    Note: You can theoretically use any database you like here. Leslie's DB technologies are portable.
1. Create a role called 'leslie' (default password is 'leslie'), but this is configurable in the server project's `config.ini`.
1. Create a database called 'leslie', which is owned by the role 'leslie'.
1. Within the 'leslie' database, create a schema called 'leslie' (also owned by 'leslie').
1. Run liquibase to generate the tables. There are two easy ways to do this:
    1. Run the ant build file, with the context set to 'PROD', i.e.\
    `ant -Dcontext=PROD db/build.xml`
    1. Run Liquibase directly from java (which is all the ant script does), i.e. on linux\
    `cd db`\
    `java -classpath lib/liquibase.jar:lib/postgresql-42.0.0.jar:changelogs liquibase.integration.commandline.Main --changeLogFile=changelogs/master.xml --contexts=PROD update`

## Building
1. Build the wars using maven by running `leslie/pom.xml` with targets `clean verify`.\
    This step is well documented [here](https://eclipsescout.github.io/6.0/beginners-guide.html#create-war-files).
1. The deployable .war files will be generated in 
    1. `leslie.ui.html.app.war/target` (client), and 
    1. `leslie.server.app.war/target` (server).

## Installing
1. Download and install your favourite web container (e.g. Tomcat).
1. For tomcat, drop your deployable war files into the `webapps` folder.
1. Give it a moment to start, and that's it, you're done.

## Notes
1. The PROD database context creates only one user called `admin` with the password `manager` (none of the development data is inserted). This user needs to create other users and set up the configuration of the system. **Make sure you change the password.**
1. Only use 'release' versions of leslie (i.e. do not install from the trunk). That is because during development, the database script for the current release is constantly changing. The only rule is that database changes must only be compatible with *previous* release versions. 
    1. If you can use a previous release, use that.
    1. If you need the features from the current release, arrange for a new release.