# Build
## Get Bonita Community : 
http://www.bonitasoft.com/products/download-bpm-software-and-documentation : download the version bundled with tomcat.
I used 6.2.1 Unzip it on your disk. This will be the dependency source folder for bonita : $BONITA_DEPENDENCY_FOLDER. 

## Get eXoPlatform : 
you can find it on community platform : http://community.exoplatform.com/portal/intranet/
Unzip it on your disk. This will be the dependency source folder : $EXO_DEPENDENCY_FOLDER

## Build :
In packaging/pom.xml, set properties exo.folder.name and bonita.folder.name with value above :
	
	<properties>
		<exo.folder.name>/home/romain/exo/exo-dependencies/platform-4.0.4</exo.folder.name>
		<bonita.folder.name>/home/romain/exo/exo-dependencies/BonitaBPMCommunity-6.2.1-Tomcat-6.0.37</bonita.folder.name>
	</properties>


Go at root folder of the extension, and type

	mvn clean install
	
When finished, go in packaging/target/, you have 3 zip : 
- bonita-server.zip (preconfigured bonita server)
- eXo-Platform-bonita-extension.zip (preconfigured eXo server, with extension already deployed)
- bonita-extension.zip (extension, to deploy in a fresh eXoPlatform bundle)


# Install
## Install Bonita
Unzip bonita-server.zip in $BONITA_HOME
Launch $BONITA_HOME/bin/catalina.sh run
When server is started, go on http://localhost:9090/bonita

We first have to create the system user. System user is the user which eXo will use to get process and tasks. He is defined in $EXO_HOME/gatein/conf/configuration.properties :
	
	org.exoplatform.bonita.systemuser=john
	org.exoplatform.bonita.systempassword=!p@ssw0rd!

For first connection on Bonita, use technical user install/install  
Then create a new user : john with password : !p@ssw0rd!  
Go in tab "Configuration" -> "Profiles", and add John in profiles "Administrators" and "Users".  
Logout  
Login with john.  
We will define default group and membership for Bonita.   
With bonita, it is possible to synchronize these information from an existing LDAP.  

Switch to "Administrator" view. Add a new group, named "consulting". Add a new role named "member". This correspond to properties 

	org.exoplatform.bonita.default.group=consulting
	org.exoplatform.bonita.default.role=member
	
in $EXO_HOME/gatein/conf/configuration.properties

Go in "Configuration" -> "Profiles", and select profile User. Edit it by adding a "Group Mapping" on group "consulting". With this, all users of consulting group will have profile "user" in bonita.

Go to "Apps Management" -> "Apps", and Install a new Apps. Select bar file in bonita-sample folder. Assign it ot group "consulting" -> all users in consulting group will be able to start this workflow.
Enable the workflow.

## Install eXo :
Here, you can choose to deploy bonita extension in a fresh eXo server, or directly use the builded one.

### Deploy extension :
Copy bonita-extension.zip in $EXO_HOME/extensions
Then, in $EXO_HOME, type command 

	extensions.sh -i bonita
	
Result is :

	 # ===============================
	 # eXo Platform Extensions Manager
	 # ===============================

	Installing bonita extension ...
	     [copy] Copying 7 files to /home/romain/exo/exo-working/eXoPlatform-4.0.4/lib
	     [copy] Copying /home/romain/exo/exo-working/eXoPlatform-4.0.4/extensions/bonita/lib/bonita-client-6.2.1.jar to /home/romain/exo/exo-working/eXoPlatform-4.0.4/lib/bonita-client-6.2.1.jar
	     [copy] Copying /home/romain/exo/exo-working/eXoPlatform-4.0.4/extensions/bonita/lib/bonita-common-6.2.1.jar to /home/romain/exo/exo-working/eXoPlatform-4.0.4/lib/bonita-common-6.2.1.jar
	     [copy] Copying /home/romain/exo/exo-working/eXoPlatform-4.0.4/extensions/bonita/lib/bonita-extension-config-2.0.0-SNAPSHOT.jar to /home/romain/exo/exo-working/eXoPlatform-4.0.4/lib/bonita-extension-config-2.0.0-SNAPSHOT.jar
	     [copy] Copying /home/romain/exo/exo-working/eXoPlatform-4.0.4/extensions/bonita/lib/bonita-extension-services-2.0.0-SNAPSHOT.jar to /home/romain/exo/exo-working/eXoPlatform-4.0.4/lib/bonita-extension-services-2.0.0-SNAPSHOT.jar
	     [copy] Copying /home/romain/exo/exo-working/eXoPlatform-4.0.4/extensions/bonita/lib/httpclient-4.2.5.jar to /home/romain/exo/exo-working/eXoPlatform-4.0.4/lib/httpclient-4.2.5.jar
	     [copy] Copying /home/romain/exo/exo-working/eXoPlatform-4.0.4/extensions/bonita/lib/httpcore-4.2.4.jar to /home/romain/exo/exo-working/eXoPlatform-4.0.4/lib/httpcore-4.2.4.jar
	     [copy] Copying /home/romain/exo/exo-working/eXoPlatform-4.0.4/extensions/bonita/lib/httpmime-4.2.5.jar to /home/romain/exo/exo-working/eXoPlatform-4.0.4/lib/httpmime-4.2.5.jar
	     [copy] Copying 1 file to /home/romain/exo/exo-working/eXoPlatform-4.0.4/webapps
	     [copy] Copying /home/romain/exo/exo-working/eXoPlatform-4.0.4/extensions/bonita/webapps/bonita-extension.war to /home/romain/exo/exo-working/eXoPlatform-4.0.4/webapps/bonita-extension.war
	Done.

	 # ===============================
	 # Extension bonita installed.
	 # ===============================

Then, type command 

	rm lib/httpclient-4.1.2.jar lib/httpcore-4.1.2.jar
	cp extensions/bonita/bonita .
	cp extensions/bonita/bin/* bin/
	
Then edit file $EXO_HOME/gatein/conf/configuration.properties and add this at the end :
	
	#Bonita
	org.exoplatform.bonita.systemuser=john
	org.exoplatform.bonita.systempassword=!p@ssw0rd!
	org.exoplatform.bonita.port=9090
	org.exoplatform.bonita.host=localhost

	org.exoplatform.bonita.default.password=!p@ssw0rd!
	org.exoplatform.bonita.default.group=consulting
	org.exoplatform.bonita.default.role=member
	

### Builded version : 	
If you prefer to take the version builded :
Unzip  eXo-Platform-bonita-extension.zip in $EXO_HOME

# Start
Launch $EXO_HOME/start_eXo.sh
When server is started, go on http://localhost:8080/portal

Create the first user with informations you want. We will name him James. Just set "password" as password for root (this is used in the sample workflow).