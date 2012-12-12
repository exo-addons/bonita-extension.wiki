This document will guide you through the steps of packaging the bonita extension on Platform 3.5.


# Required Downloads

1. Download [eXo Platform 3.5.5](http://www.exoplatform.com/exo-platform-3.5-trial/eXo-Platform-3.5.zip) and unzip it to ```{PLF_HOME}```.
2. Download [Bonita Open Solution Deployement (BOS-5.7.2-deploy.zip)](http://www.bonitasoft.com/products/BPM_downloads/all) and unzip it to ```BOS-5.7.2-deploy```

# Packaging 
## Changes in bonita.war

### Add the authentication filter

From ```BOS-5.7.2-deploy/``` choose the ```bonita.war``` "with_execution_engine_without_client" in bonita_user_experience folder and modifiy it as follows:

- Add this filter to ```web.xml``` :    

```xml	 
<filter>    
  <filter-name>Web Authentication Filter</filter-name>
  <filter-class>org.exoplatform.bonitasoft.filter.SetCredentialsInSessionFilter</filter-class>
</filter>
<filter-mapping>
  <filter-name>Web Authentication Filter</filter-name>
  <url-pattern>/*</url-pattern>
</filter-mapping>				  
```
				  
- Add the ```bonita-extension-compnent-api-filter-1.0.0-SNAPSHOT.jar``` in ```/WEB-INF/lib``` 

### Override the Bonita XP Look and Feel
If you want the Bonita console look and feel to fit with Platform, you must overwrite somes files in bonita.war:

   - Unzip the jar ```bonita-extension-resources-1.0.0-SNAPSHOT.jar``` in ```BONITA-RESOURCES``` folder, then copy files over an exploded ```bonita.war```:

```cp BONITA-RESOURCES/WEB-INF/classes/html/bonita_default_confirm.html bonita.war/WEB-INF/classes/html/bonita_default_confirm.html
    cp BONITA-RESOURCES/WEB-INF/classes/org/bonitasoft/console/public/admin.html bonita.war/WEB-INF/classes/org/bonitasoft/console/public/admin.html
    cp BONITA-RESOURCES/WEB-INF/classes/org/bonitasoft/console/public/BonitaConsole.html bonita.war/WEB-INF/classes/org/bonitasoft/console/public/BonitaConsole.html
    cp BONITA-RESOURCES/WEB-INF/classes/org/bonitasoft/console/public/css/bonita_forms.css bonita.war/WEB-INF/classes/org/bonitasoft/console/public/css/bonita_forms.css
    cp BONITA-RESOURCES/WEB-INF/classes/org/bonitasoft/console/public/css/BonitaConsole.css bonita.war/WEB-INF/classes/org/bonitasoft/console/public/css/BonitaConsole.css
    cp BONITA-RESOURCES/WEB-INF/classes/org/bonitasoft/console/public/css/BonitaConsoleExt.css bonita.war/WEB-INF/classes/org/bonitasoft/console/public/css/BonitaConsoleExt.css
    cp BONITA-RESOURCES/console/gwt/chrome/chrome.css bonita.war/console/gwt/chrome/chrome.css
    cp BONITA-RESOURCES/console/BonitaConsole.html bonita.war/console/BonitaConsole.html
    cp BONITA-RESOURCES/console/admin.html bonita.war/console/admin.html
    cp BONITA-RESOURCES/console/css/bonita_form_application_default.css bonita.war/console/css/bonita_form_application_default.css
    cp BONITA-RESOURCES/console/css/bonita_form_page_default.css bonita.war/console/css/bonita_form_page_default.css
    cp BONITA-RESOURCES/console/css/bonita_forms.css bonita.war/console/css/bonita_forms.css
    cp BONITA-RESOURCES/console/css/BonitaConsole.css bonita.war/console/css/BonitaConsole.css
    cp BONITA-RESOURCES/console/css/BonitaConsoleExt.css bonita.war/console/css/BonitaConsoleExt.css
    cp BONITA-RESOURCES/console/css/logon.css bonita.war/console/css/logon.css
```
   
- Rezip ```bonita.war``` and move it to  ```{PLF_HOME}/webapp```
	 
	 
## Changes in bonita-server-rest.war
- ADD the jar ```bonita-server-auth-5.7.2.jar``` in ```/WEB-INF/lib``` of ```bonita-server-rest.war```, in ```./BOS-5.7.2-deploy/bonita_execution_engine/interfaces/REST/with_engine```.
- After modification, add ```bonita-server-rest.war``` into  ```{PLF_HOME}/webapp```.

## Changes in eXo Platform

- Add the bonita datasource configuration in ```{PLF_HOME}/conf/context.xml``` :

```xml
<Resource name="bonita/default/journal"  
              auth="Container"  
              type="javax.sql.DataSource" 
              maxActive="100"  
              minIdle="10"  
              maxWait="10000"  
              initialSize="1" 
              maxPoolSize="15" 
              minPoolSize="3"
              maxConnectionAge="0"
              maxIdleTime="1800"
              maxIdleTimeExcessConnections="120"
              idleConnectionTestPeriod="30"
              acquireIncrement="3"
              testConnectionOnCheckout="true"
              removeAbandoned="true" 
              logAbandoned="true" 
              username="bonita" 
              password="bpm"              
              driverClassName="org.h2.Driver"
                  url="jdbc:h2:file:${BONITA_HOME}/server/default/work/databases/bonita_journal.db;FILE_LOCK=NO;MVCC=TRUE;DB_CLOSE_ON_EXIT=TRUE"/>     

     <Resource name="bonita/default/history"  
              auth="Container"  
              type="javax.sql.DataSource" 
              maxActive="100"  
              minIdle="10"  
              maxWait="10000"  
              initialSize="1" 
              maxPoolSize="15" 
              minPoolSize="3"
              maxConnectionAge="0"
              maxIdleTime="1800"
              maxIdleTimeExcessConnections="120"
              idleConnectionTestPeriod="30"
              acquireIncrement="3"
              testConnectionOnCheckout="true"
              removeAbandoned="true" 
              logAbandoned="true" 
              username="bonita" 
              password="bpm"
              driverClassName="org.h2.Driver"                  
                  url="jdbc:h2:file:${BONITA_HOME}/server/default/work/databases/bonita_history.db;FILE_LOCK=NO;MVCC=TRUE;DB_CLOSE_ON_EXIT=TRUE"/>
```

- Add bonita's authentication configuration in ```{PLF_HOME}/conf/jaas.conf```


			      /**
				* Performs the authentication of the users using the authentication
				* service configured in Bonita environment configuration file
				*/
				BonitaAuth {
				  org.ow2.bonita.identity.auth.BonitaIdentityLoginModule required;
				};

				/**
				* Used to retrieve the credentials of the user and save them in the 
				* context shared between the LoginModules stacked in the LoginContext
				*/

				BonitaStore {
				  org.ow2.bonita.identity.auth.BonitaRESTLoginModule required restUser="restuser" restPassword="restbpm";
				};

				/**
				 * Used by the REST server
				 */
				BonitaRESTServer {
				  org.ow2.bonita.identity.auth.BonitaRESTServerLoginModule required logins="restuser" passwords="restbpm" roles="restuser";
				};


- Edit ```{PLF_HOME}/bin/setenv.bat```  to pass a few system properties 

```
    set BPM_HOSTNAME=localhost
    set BPM_HTTP_PORT=8080
    set BPM_URI=http://%BPM_HOSTNAME%:%BPM_HTTP_PORT%

    set BPM_OPTS=-Dorg.exoplatform.runtime.conf.gatein.host=%BPM_HOSTNAME% %BPM_OPTS%
    set BPM_OPTS=-Dorg.exoplatform.runtime.conf.gatein.port=%BPM_HTTP_PORT% %BPM_OPTS%
    set BPM_OPTS=-Dorg.exoplatform.runtime.conf.gatein.portal=portal %BPM_OPTS%
    set BPM_OPTS=-Dorg.exoplatform.runtime.conf.cas.server.name=%BPM_URI% %BPM_OPTS%
    set BONITA_HOME=-DBONITA_HOME=%CATALINA_HOME%\bonita
    set REST=-Dorg.ow2.bonita.rest-server-address=%BPM_URI%/bonita-server-rest -Dorg.ow2.bonita.api-type=REST
    set CATALINA_OPTS=%CATALINA_OPTS% %BONITA_HOME% %REST% %BPM_OPTS%
```

- Unzip ```bonita-extension-resources-1.0.0-SNAPSHOT.jar``` and move the ```bonita/``` folder wich contains the bonita database configuration to  ```/{PLF_HOME}```

- Move ```h2-1.2.139.jar``` under ```/BOS-5.7.2-Tomcat-6.0.33/lib/bonita``` to ```/{PLF_HOME}/lib```. This jar can be founded in ./BOS-5.7.2-Tomcat-6.0.33/lib

- Add builded jar in ```{PLF_HOME}/lib``` :
   - bonita-extension-component-config-1.0.0-SNAPSHOT.jar
   - bonita-extension-component-api-services-1.0.0-SNAPSHOT.jar
   - bonita-extension-component-api-uiextension-1.0.0-SNAPSHOT.jar

- Add builded war in ```{PLF_HOME}/webapps``` :
   - bonita-extension.war
   - bonita-portlet.war

- Delete jars  "exo-ecms-ext-workflow-bp-jbpm-*.jar" from ```{PLF_HOME}/lib``` :
   

Going Further
=============
Continue with [Install Guide](InstallGuide) then finish with the [User Guide](User-Guide).