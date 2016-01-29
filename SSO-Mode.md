Prerequire :
To use Bonita Extension with SSO mode, you will have to configure SSO between eXo and Bonita. In addition, both application should be accessible with same url (same host, and same port), for prevent Javascript Cross Site Scripting exception. 
This can be easily done with an Apache.

Configuration : 
Add in gatein/conf/exo.properties :

`bonita.server.url=http://hostname/`

`bonita.usesso=true`

Then, Bonita Portlet will be able to directly get tasks and process from Bonita Instance. 
Requests on Bonita Rest API are done by ajax.

![Bonita Portlet](https://raw.githubusercontent.com/exo-addons/bonita-extension/develop/doc/img/bonita-portlet.png)

By clicking on a task in your task list, or on a process in the process list, you will be redirect to Bonita Portal. 
