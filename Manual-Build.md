Manual build
=====================

Get Bonita Community : 
----------------------
http://www.bonitasoft.com/products/download-bpm-software-and-documentation : download the version bundled with tomcat.
I used 6.0.3. Unzip it on your disk. Bonita working dir will be named BONITA_HOME.
Configure Bonita to use another port than 8080 (in $BONITA_HOME/conf/server.xml)

Get eXoPlatform : 
----------------- 
you can find it on community platform : http://community.exoplatform.com/portal/intranet/
Unzip it on your disk. eXo working dir will be named EXO_HOME

Copy :
------
- $BONITA_HOME/bonita/client dans $EXO_HOME/bonita
- $BONITA_HOME/webapps/bonita/WEB-INF/lib/bonita-client-6.0.x.jar to $EXO_HOME/lib/
- $BONITA_HOME/webapps/bonita/WEB-INF/lib/bonita-common-6.0.x.jar to $EXO_HOME/lib/
- $BONITA_HOME/webapps/bonita/WEB-INF/lib/httpmime-4.2.5.jar to $EXO_HOME/lib/

Replace :
--------
- $EXO_HOME/lib/httpcore-4.1.2.jar by $BONITA_HOME/webapps/bonita/WEB-INF/lib/httpcore-4.2.4.jar
- $EXO_HOME/lib/httpclient-4.1.2.jar by $BONITA_HOME/webapps/bonita/WEB-INF/lib/httpclient-4.2.5.jar

Configuration :  
-----------------
Edit file $EXO_HOME/bonita/client/conf/bonita-client.properties. Comment this :

    org.bonitasoft.engine.api-type = LOCAL  

and uncomment that :

	org.bonitasoft.engine.api-type = HTTP  
	server.url = http://localhost:8080 #change localhost and port to your bonita server name and port  
	application.name = bonita  
	  
This configuration will said to bonita-client (layer which access to bonita server) where is the bonita server


Edit file $EXO_HOME/gatein/conf/configuration.properties, and add theses properties :

		org.exoplatform.bonita.systemuser=john
		org.exoplatform.bonita.systempassword=!p@ssw0rd!
		org.exoplatform.bonita.port=8080
		org.exoplatform.bonita.host=localhost #change localhost and port to your bonita server name and port (must be same as below)
		
This indicate to eXo how to contact bonita server, and with which service account. john must exists in Bonita Organization. If you create another user for communication purpose, with different password, change it in this configuration file.

		org.exoplatform.bonita.default.password=!p@ssw0rd!
		org.exoplatform.bonita.default.group=Consulting
		org.exoplatform.bonita.default.role=member
		
This indicate how to manage a exo user which not exists on Bonita. At first call with this user, he will be created in Bonita, with default.password password. In addition, he will be put in default.group, with default.role.
	
CAREFUL : default.group, default.role and systemuser MUST exists in Bonita, you have to create it manually in bonita console. At first start, default account to create first user is install/install. Create your system user with this account.

Rename 

	$TOMCAT_HOME/bin/setenv-customize.sample.sh
	
to 

	$TOMCAT_HOME/bin/setenv-customize.sh
	
and add this in this file :

	BONITA_HOME="-Dbonita.home=${CATALINA_HOME}/bonita"
	CATALINA_OPTS="$CATALINA_OPTS ${BONITA_HOME}"
	
It's indicated to bonita-client in eXoServer where he can find his properties file.


Copy the jar resulting from the build of module bonita-filter ${BONITA_SRC_DIR}/bonita-filter/target/bonita-extension-filter-x.X.jar to ${BONITA_HOME}/webapps/bonita/WEB-INF/lib/

Edit $BONITA_HOME/webapps/bonita/WEB-INF/web.xml, and add filter declaration :

		<filter>
			<filter-name>GenerateSessionFilter</filter-name>
			<filter-class>org.exoplatform.bonita.filter.GenerateSessionFilter</filter-class>
		</filter>
		
and filter mapping :
	
		<filter-mapping>
			<filter-name>GenerateSessionFilter</filter-name>
			<url-pattern>/getForm</url-pattern>
		</filter-mapping>