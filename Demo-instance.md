A demo instance of leslie has been installed on Openshift: 
* [http://leslie-onemanband.rhcloud.com/org.leslie.ui.html](http://leslie-onemanband.rhcloud.com/org.leslie.ui.html)

Currently, demo user credentials are as follows:
* admin/manager (admin user - has all rights)
* dra/dra (general manager - has administration permission)
* dmi/dmi (project manager)
* dma/dma (team member)
* mdo/mdo (team member)
* iza/iza (team member)

## Server info
* 1GB disk space
* 512MB memory
* Best-effort [service quality](https://docs.openshift.com/enterprise/3.2/dev_guide/compute_resources.html#quality-of-service-tiers)  (will [auto-idle](https://developers.openshift.com/managing-your-applications/idling.html) after 24hrs, lowest priority cpu, may be killed if the server needs memory)
* Free
* More info [here](https://developers.openshift.com/managing-your-applications/resource-management.html)

## Deployment
An upstream git repo called `openshift` has been added. When you push code here, the following things will happen automatically:
1. The demo instance (tomcat server) is stopped.
1. The code is recompiled on the server (without tests) and WAR files are built.
1. The existing deployment in tomcat is removed, and the newly-built WAR files are installed on tomcat.
1. The database is cleaned and updated.
1. The tomcat server is restarted.

To trigger a redeploy, use the following git command:

    git push openshift

## Performance
Since server resources are quite restrictive, this deployment environment is not ideal. Starting and stopping are particularly slow operations, and you may experience sluggishness with the user interface. 

If the application was idling, it will take some time to restart (you will receive a server maintenance error until it starts).

She's not the fastest horse in the race. Please be patient.