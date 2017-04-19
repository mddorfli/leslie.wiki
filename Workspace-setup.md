This guide walks you through setting up the Leslie workspace environment. It fairly closely follows the [Eclipse Scout Beginners Guide](http://eclipsescout.github.io/6.0/beginners-guide.html), except that it is specific to the Leslie project. Refer to the Hello World instructions in the beginners guide if you have difficulties.

1. **Download Eclipse for Scout Developers**
    1. The current version (at the time of writing) is Neon.2, and the installer can be downloaded from <https://www.eclipse.org/downloads/>.
    1. Launch the installer, and select the Eclipse Scout version.

1. **Check out the Leslie project**
    1. Start Eclipse and create a new workspace. Switch to the Git perspective and add leslie as new repository, using this url <https://github.com/mddorfli/leslie>.
    1. Import all projects into your workspace.\
    Note: If you are prompted to install maven plugin connectors, [do it](http://eclipsescout.github.io/6.0/beginners-guide.html#img-sdk_new_project_connector).

1. **Trigger the build**\
    Right-click on `leslie/pom.xml` and run it as a maven build (use goals `clean verify`). This will begin the long process of downloading required maven resources.\
    This is actually a really slow process, and for me took over an hour. I don't know why.

1. **Setup the dev database**
    1. Manually (using pgAdminIII) create a postgresql role called 'leslie' with password 'leslie'.
    1. Create a database called 'leslie', which is owned by the role 'leslie'.
    1. Right-click on `db/build.xml` and launch it as an ant script. 
    1. When prompted, select the 'DEV' context. The database will be created, and populated with sample data.

1. **Launch the development app**
    1. To launch the server application, right-click on `leslie.server.app.dev/[webapp] dev server.launch` and launch it.
    1. To launch the client application, right-click on `leslie.ui.html.app.dev/[webapp] dev ui.launch` and launch it.
    1. It takes a moment to start. Navigate your browser to <http://localhost:8082> to open the application.
    1. The application logins can be found in the `users` database table. For development, passwords are the same as their usernames.

