A demo instance of leslie has been installed on Openshift: 
[http://leslie-onemanband.rhcloud.com/org.leslie.ui.html](http://leslie-onemanband.rhcloud.com/org.leslie.ui.html)

## Constraints
* 1GB disk space
* 500MB memory

## Deployment
An upstream server called `openshift` has been added. When you push code here, the following things will happen automatically:
# The demo instance (tomcat server) is stopped.
# The code is recompiled on the server (without tests) and WAR files are built.
# The existing deployment in tomcat is removed, and the newly-built WAR files are installed on tomcat.
# The database is cleaned and updated.
# The tomcat server is restarted.

To trigger an update, use the following git command (from command-line):

    git push openshift

It is a lengthy, and 

