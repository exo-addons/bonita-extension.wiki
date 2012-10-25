This extension is created to make easier the integration of Bonita within eXo Platform.
We are going to explain the steps of integration in this document.

# Changes in bonita.war


## Add the authentication filter

From ```BOS-5.7.2-deploy``` choose the ```bonita.war``` "with_execution_engine_without_client" and modifiy it as follows:

- Add this filter to ```web.xml``` :    
	 
                   <filter>    
                        <filter-name>Web Authentication Filter</filter-name>
                       <filter-class>org.exoplatform.bonitasoft.filter.SetCredentialsInSessionFilter</filter-class>
                    </filter>
                  <filter-mapping>
                        <filter-name>Web Authentication Filter</filter-name>
                        <url-pattern>/*</url-pattern>
                  </filter-mapping>
				  
				  
- ADD the ```bonita-extension-compnent-api-filter-3.5.5-SNAPSHOT.jar``` in ```/WEB-INF/lib``` 

## Override the Bonita XP Look and Feel
If you want the Bonita console look and feel to fit with Platform, you must overwrite somes files in bonita.war:

   - Unzip the jar ```bonita-extension-resources-3.5.5-SNAPSHOT.jar``` in ```{BONITA-RESOURCES}``` folder
   - Move ```{BONITA-RESOURCES}/WEB-INF/classes/html/bonita_default_confirm.html``` to ```{bonita.war}/WEB-INF/classes/html/bonita_default_confirm.html```
   - Move ```{BONITA-RESOURCES}/WEB-INF/classes/org/bonitasoft/console/public/admin.html``` to ```{bonita.war}/WEB-INF/classes/org/bonitasoft/console/public/admin.html```
  - Move ```{BONITA-RESOURCES}/WEB-INF/classes/org/bonitasoft/console/public/BonitaConsole.html``` to ```{bonita.war}/WEB-INF/classes/org/bonitasoft/console/public/BonitaConsole.html```
  - Move ```{BONITA-RESOURCES}/WEB-INF/classes/org/bonitasoft/console/public/css/bonita_forms.css``` to ```{bonita.war}/WEB-INF/classes/org/bonitasoft/console/public/css/bonita_forms.css```
  - Move ```{BONITA-RESOURCES}/WEB-INF/classes/org/bonitasoft/console/public/css/BonitaConsole.css``` to ```{bonita.war}/WEB-INF/classes/org/bonitasoft/console/public/css/BonitaConsole.css```
  - Move ```{BONITA-RESOURCES}/WEB-INF/classes/org/bonitasoft/console/public/css/BonitaConsoleExt.css``` to ```{bonita.war}/WEB-INF/classes/org/bonitasoft/console/public/css/BonitaConsoleExt.css```
  - Move ```{BONITA-RESOURCES}/console/gwt/chrome/chrome.css``` to ```{bonita.war}/console/gwt/chrome/chrome.css```
  - Move ```{BONITA-RESOURCES}/console/BonitaConsole.html``` to ```{bonita.war}/console/BonitaConsole.html```
  - Move ```{BONITA-RESOURCES}/console/admin.html``` to ```{bonita.war}/console/admin.html```
  - Move ```{BONITA-RESOURCES}/console/css/bonita_form_application_default.css``` to ```{bonita.war}//console/css/bonita_form_application_default.css```
   - Move ```{BONITA-RESOURCES}/console/css/bonita_form_page_default.css``` to ```{bonita.war}/console/css/bonita_form_page_default.css```
  - Move ```{BONITA-RESOURCES}/console/css/bonita_forms.css``` to ```{bonita.war}/console/css/bonita_forms.css```
  - Move ```{BONITA-RESOURCES}/console/css/BonitaConsole.css``` to ```{bonita.war}/console/css/BonitaConsole.css```
  - Move ```{BONITA-RESOURCES}/console/css/BonitaConsoleExt.css``` to ```{bonita.war}/console/css/BonitaConsoleExt.css```
   - Move ```{BONITA-RESOURCES}/console/css/logon.css``` to ```{bonita.war}/console/css/logon.css```

   
- After modification, add bonita.war into  ```{PLF_HOME}/webapp```
	 
	 
# Changes in bonita-server-rest.war
- ADD the jar ```bonita-server-auth-5.7.2.jar``` in ```/WEB-INF/lib``` of ```bonita-server-rest.war```.
- After modification, add ```bonita-server-rest.war``` into  ```{PLF_HOME}/webapp```.

# Changes in eXo configuration files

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

- Add bonita's authentication configuration in ```{PLF_HOME}/conf/jaas.xml```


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


				set BPM_HOSTNAME=localhost
				set BPM_HTTP_PORT=8080
				set BPM_URI=http://%BPM_HOSTNAME%:%BPM_HTTP_PORT%
				rem set BPM_URI=http://%BPM_HOSTNAME%

				set BPM_OPTS=-Dorg.exoplatform.runtime.conf.gatein.host=%BPM_HOSTNAME% %BPM_OPTS%
				set BPM_OPTS=-Dorg.exoplatform.runtime.conf.gatein.port=%BPM_HTTP_PORT% %BPM_OPTS%
				set BPM_OPTS=-Dorg.exoplatform.runtime.conf.gatein.portal=portal %BPM_OPTS%

				set BPM_OPTS=-Dorg.exoplatform.runtime.conf.cas.server.name=%BPM_URI% %BPM_OPTS%

				set BONITA_HOME=-DBONITA_HOME=%CATALINA_HOME%\bonita
				set REST=-Dorg.ow2.bonita.rest-server-address=%BPM_URI%/bonita-server-rest -Dorg.ow2.bonita.api-type=REST

				set CATALINA_OPTS=%CATALINA_OPTS% %BONITA_HOME% %REST% %BPM_OPTS%


# Add Bonita Folder

Unzip ```bonita-extension-resources-3.5.5-SNAPSHOT.jar``` and move the ```bonita/``` folder wich contains the bonita database configuration under ```/ressources/``` to  ```/{PLF_HOME}```


# Add h2 jar
Move ```h2-1.2.139.jar``` under ```/BOS-5.7.2-Tomcat-6.0.33/lib/bonita``` to ```/{PLF_HOME}/lib```



Going Further
=============
Continue with [Install Guide](InstallGuide) then finish with the [User Guide](UserGuide).