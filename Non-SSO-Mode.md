With non SSO mode, when you display for the first time the Bonita Portlet, you will be able to configure how to access to your bonita instance : 
- Server Url
- Login
- Password

![Configuration Screen](https://raw.githubusercontent.com/exo-addons/bonita-extension/develop/doc/img/bonita-configuration-screen.png)

You can autofill the field "Server Url" by adding this property in gatein/conf/exo.properties :
`bonita.server.url=http://bonitaServerName`

Enter your bonita information and save configuration. Then, the portlet will get task list and process list from Bonita Instance :

![Bonita Portlet](https://raw.githubusercontent.com/exo-addons/bonita-extension/develop/doc/img/bonita-portlet.png)

By clicking on a task in your task list, or on a process in the process list, you will be redirect to Bonita Portal. 
As there is no SSO configured, you will have to log into Bonita Portal.

