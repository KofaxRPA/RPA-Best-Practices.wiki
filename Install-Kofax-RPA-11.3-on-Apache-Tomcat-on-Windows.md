Kofax RPA should be installed on Apache Tomcat for security, scalability, high availability and disaster recovery.
You need* to install Kofax RPA on Tomcat to get access to
* Kapplets
* Robot Filesystem (RFS)
* Access to Microsoft SQL Server, Postgres, MySQL Oracle, etc databases for your production databases
* [SAML](https://en.wikipedia.org/wiki/Security_Assertion_Markup_Language) for user management.
* Audit log. (see chapter 8 of Administrator's Guide)  
\**The use of Kofax RPA without Apache Tomcat is officially **deprecated** by Kofax and **not** intended for production usage.*

This simple guide is for installing a stand-alone Kofax RPA on a single laptop. That is why it uses **localhost** for the machine names everywhere. Adjust accordingly if you install different components on different machines.

## Install Prerequsite Software
1. Check the [11.3 Technical Specifications](http://docshield.kofax.com/RPA/en_US/11.3.0_5cdzhlgb3t/print/KofaxRPATechnicalSpecifications_11.3.0_EN.pdf)  
1. Download and install AdoptOpenJDK 11 or higher from https://adoptium.net/temurin/releases. *please use a version earlier than 17 if you need LDAP*.
1. Download and install Apache Tomcat 9.0.50 or higher from https://tomcat.apache.org/download-90.cgi.
  * Give it a username and password for Tomcat Administrator Login.
  * Give it the path to the JDK you installed (don't included **bin\**)  
*C:\Program Files\Eclipse Adoptium\jdk-17.0.3.7-hotspot*  
 * Tomcat will be visible on the Task Bar and it is running. Open it at (http://localhost:8080).  
![image](https://user-images.githubusercontent.com/47416964/172873836-3f8a7257-ace5-4fa4-ba2b-916555b9c65a.png)  
![image](https://user-images.githubusercontent.com/47416964/172874119-67ae7544-7250-4cbb-885a-6f15440a8c77.png)  
## Install your database
1. Install your Database System ([Microsoft SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads), [Postgres](https://www.postgresql.org/), [MySQL](https://www.mysql.com/), etc)
  * I downloaded Postgres 13.7 from (https://www.enterprisedb.com/downloads/postgres-postgresql-downloads).
2. Install the JDBC drivers for your database into the folder **c:\Program Files\Apache Software Foundation\Tomcat 9.0\lib**  
  * [Microsoft SQL Server JDBC Driver](https://docs.microsoft.com/en-us/sql/connect/jdbc/microsoft-jdbc-driver-for-sql-server?view=sql-server-2017)  
  * [PostgreSQL JDBC Driver](https://jdbc.postgresql.org/)  
  * [MySQL JDBC Connector](https://www.mysql.com/products/connector/)
3. Download and install Kofax RPA from https://delivery.kofax.com.  
Make sure that **Management Console WAR** is selected in the installation.  
  This will put all 3 Tomcat applications **ManagementConsole.war**, **kapplets.war** and **rfs.war** into the **C:\Program Files\Kofax RPA 11.3.0.1.299 x64\WebApps** folder.
### Configure Microsoft SQL Server
  1. Enable TCP/IP for Microsoft SQL Server in **Sql Server Configuration Manager**  
![image](https://user-images.githubusercontent.com/47416964/89208291-58e21180-d5bc-11ea-91f6-8333b4c820ca.png)
  1. Make sure your firewall is open for the required ports. Eg SQL Server https://docs.microsoft.com/en-us/sql/sql-server/install/configure-the-windows-firewall-to-allow-sql-server-access?view=sql-server-ver15
  1. Check that TCP port=1433 under **IPAxx** which is pointed at IP Address 128.0.0.1. Leave TCP Dynamic Ports **empty**.  
![image](https://user-images.githubusercontent.com/47416964/89217213-11fc1800-d5cc-11ea-8e9c-e13bc27dd42f.png)
https://www.youtube.com/watch?v=OTyuCc-r3iM
  1. Restart your SQL Server instance.  
![image](https://user-images.githubusercontent.com/47416964/89216663-16740100-d5cb-11ea-9150-b9f172805c18.png)

## Prepare Databases  
You will need to create 5 databases/Schemas for Kofax RPA
* Management Console database
* Log database
* Robot data database
* Kapplet database
* optional Robot File System Database  
* optional Audit Log database  
* Optional Statistics Database for Kofax Analytics  
![image](https://user-images.githubusercontent.com/47416964/89187613-d0ed0f00-d59d-11ea-8479-193ebe17990e.png)

You could put all of these together in one database, but is better to keep them separate. Kofax Analytics only needs to see the Log database - it should not be able to see robots or credentials data.  
The Robot data database should definitely be separate, because robot developers need to have write access to it and it could potentially contain personal or customer information which underlay strong data security policies, and you definitely do not want robot developers have read/write/drop access to Management Console data. The audit database contains far more information than Kofax Analytics can or should see and is definitely not a database that robot developers should be able to see or edit, because they are also being audited!  

# Configure Tomcat
You will need to create the following file **C:\Program Files\Apache Software Foundation\Tomcat 8.5\conf\Catalina\localhost\ManagementConsole.xml** so that the Management Console can connect to the SQL Databases. See page 33 of [Administrator's Guide 11.3](http://docshield.kofax.com/RPA/en_US/11.3.0_5cdzhlgb3t/print/KofaxRPAAdministratorsGuide_EN.pdf).  
Make sure that the change **username**, **password**, **servername** and **DatabaseName** for the Management Console database (eg **rpa_mc**) in the XML file.  
## SQL Server Version
you will need to add **;encrypt=false** when using SQL Server 2019, as it defaults to encryption being on.
```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<Context useHttpOnly="true">
	<WatchedResource>WEB-INF/web.xml</WatchedResource>
	<Resource name="jdbc/kapow/platform" auth="Container" type="javax.sql.DataSource" 
		username="*****" password="*****"
		driverClassName="com.microsoft.sqlserver.jdbc.SQLServerDriver"
		validationQuery="SELECT 1" testOnBorrow="true"
		url="jdbc:sqlserver://${ServerName};databaseName=${Schema}\*****:1433;databaseName=*****"/>
</Context>
```
## MySQL Version
```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<Context useHttpOnly="true">
	<WatchedResource>WEB-INF/web.xml</WatchedResource>
	<Resource name="jdbc/kapow/platform" auth="Container" type="javax.sql.DataSource" maxTotal="100" maxIdle="30"
		maxWaitMillis="-1" validationQuery="/* ping */" testOnBorrow="true" username="*****" password="*****"
		driverClassName="com.mysql.jdbc.Driver"
		url="jdbc:mysql://localhost:3306/Database_Name?useUnicode=yes&amp;characterEncoding=UTF-8&amp;rewriteBatchedStatements=true"/>
</Context>
```
## PostGreSQL Version
```xml
<?xml version="1.0" encoding="ISO-8859-1"?>
<Context useHttpOnly="true">
	<WatchedResource>WEB-INF/web.xml</WatchedResource>
	<Resource name="jdbc/kapow/platform" auth="Container" type="javax.sql.DataSource" 
		username="*****" password="*****"
		driverClassName="org.postgresql.Driver"
		validationQuery="SELECT 1" testOnBorrow="true"
		url="jdbc:postgresql://localhost:5432/Database_Name"/>
</Context>
```
# Deploy Management Console to Tomcat
1. Copy **"c:\Program Files\Kofax RPA 11.0.0.1 241 x64\WebApps\ManagementConsole.war"**
to the folder **"c:\Program Files\Apache Software Foundation\Tomcat 8.5\webapps"**.
1. *Stop* and *Start* Tomcat from the icon in the Notification Area on the Windows Taskbar.
1. Open the Management Console at (http://localhost:8080/ManagementConsole/).

# Add Robot Logging Database
1. Create a database called **RPA_Logs** in your Database Admin tool.
2. In **Management Console/Admin/General/Roboserver Log Database** Configure your database settings.
3. Test and close.

# Add Database for Robots to store and load data
1. Create a database called **RPA_Data** in your Database Admin tool.
1. In **Management Console/Repository/Database Mappings** delete the **objectdb** database mapping.
2. In **Management Console/Admin/Roboservers** Click **⋮** on **Non Production** cluster and select **Cluster Settings**.
![image](https://user-images.githubusercontent.com/47416964/173047760-8fbe5d84-74e0-4d40-85e5-579a89c399c1.png).
2. Click **New Database** and configure the database **RPA_Data**.
2. Test and close.
2. In **Management Console/Repository/Database Mappings** make a database mapping.  
![image](https://user-images.githubusercontent.com/47416964/173051535-c500fb2b-69a0-431a-9ef0-7549b00e6a20.png)
2. In **Management Console/Settings/Design Studio** you can configure if this database is available to the Design Studio.  *Note that this guide uses **localhost** for machine names, so it will only work for a Design Studio on the same machine!*.
# Point Design Studio at MC on Tomcat
1. In **Design Studio** open **Settings/DesignStudioSettings/ManagementConsoles** and add a **Tomcat** entry.  
![image](https://user-images.githubusercontent.com/47416964/173052474-1934e88d-85c7-4acb-b440-a0eb963c4294.png)  
2. You can now see your Tomcat Management Console and the **RPA_Data** database.  
![image](https://user-images.githubusercontent.com/47416964/173052755-034d02cf-8ecb-4fb3-9d23-7b581763c5b9.png)

# Add a Roboserver as a Windows Service
*See page 88 of [Admin Guide](http://docshield.kofax.com/RPA/en_US/11.3.0_5cdzhlgb3t/print/KofaxRPAAdministratorsGuide_EN.pdf)*
1. In **MC/Admin/Users&groups/Users** create a user called **Roboserver**. Give it a password. You will need the password in step 6.
2. In **MC/Admin/Users&groups/Groups** create a group **Roboservers** and add the user *Roboserver*.  
![image](https://user-images.githubusercontent.com/47416964/173053423-f6d77267-57e0-438a-b7a4-0fd10a5d0f3a.png)
2. In **MC/Admin/Projects/DefaultProject/Edit/Permissions** add the Project Role **RoboServer** with the Group **Roboservers**.
![image](https://user-images.githubusercontent.com/47416964/173059799-e5b0cc9c-ea1a-40c0-a891-b2132c102218.png)
2. In **Windows/Add, edit or remove other users** Create a local user account called **RPA_Service**  .  
![image](https://user-images.githubusercontent.com/47416964/173056726-eea30e0d-5a20-48d1-88cf-703a2c7196b7.png)
2. Give this user permission to run Windows Services in Windows **Local Security Policy/LocalPolicies/Log on as a service**.  
![image](https://user-images.githubusercontent.com/47416964/173057023-37e8e173-0240-4533-b5a9-cfce7aefdda4.png)
2. Open a Windows Commmand Prompt with Admin Rights and type
```cmd
cd "c:\Program Files\Kofax RPA 11.3.0.1.299 x64\bin"
set Version=11.3.0.1
set Port=50001
set Cluster=Non Production
set RoboserverPassword=*****
set MC=http://roboserver:%RoboserverPassword%@localhost:8080/ManagementConsole
set User=RPA_Service
set ServiceName=Kofax RPA RoboServer:%Port% %Cluster% %Version%
ServiceInstaller.exe -i RoboServer.conf wrapper.ntservice.account=.\%User% wrapper.ntservice.password.prompt=true wrapper.ntservice.name="%ServiceName%" wrapper.ntservice.starttype="Manual" wrapper.syslog.loglevel=INFO wrapper.app.parameter.1="-p" wrapper.app.parameter.2="%Port%" wrapper.app.parameter.3="-mcUrl" wrapper.app.parameter.4="%MC%" wrapper.app.parameter.5="-cl" wrapper.app.parameter.6="%Cluster%"
```
2. Enter the password for the local account to run the service. 
3. Open **Windows Services Panel**. Start the Service. The Status will change to **Running**.
4. You can change its startup type to **Automatic (Delayed)**.  
![image](https://user-images.githubusercontent.com/47416964/173058677-b3679bf7-bcfe-45af-b8b5-c998f8fc7473.png)
5. Check that the Roboserver appears in **Management Console/Admin/Roboservers**.
6. If it is not running look at the Roboserver log in **C:\Users\RPA_Service\AppData\Local\Kofax RPA\11.3.0.1_299\Logs**  
2. You can remove the service with
```cmd
ServiceInstaller.exe -r RoboServer.conf wrapper.ntservice.name=%ServiceName%
```
2. You can repeat the Service Step above with a different Port Number, eg 50002 to add more Roboservers. Each Roboserver needs its own unique Port Number.
# Install Robot File System
The Robot File System is easy to install and configure. See page 84 of the [Admin Guide](http://docshield.kofax.com/RPA/en_US/11.3.0_5cdzhlgb3t/print/KofaxRPAAdministratorsGuide_EN.pdf).  
Note that the MC URL is http://admin:admin@localhost:8080/ManagementConsole  
# Install Kapplets
*This is the configuration for PostgreSQL*.  

1. Create a new Database called **RPA_Kapplets**.
2. Copy **C:\Program Files\Kofax RPA 11.3.0.1.299 x64\WebApps\kapplets.war** to **C:\Program Files\Apache Software Foundation\Tomcat 9.0\webapps**
2. Create file **C:\Program Files\Apache Software Foundation\Tomcat 9.0\conf\Catalina\localhost\kapplets.xml** with following content. [Installation Guide](http://docshield.kofax.com/RPA/en_US/11.3.0_5cdzhlgb3t/print/KofaxRPAInstallationGuide_EN.pdf) page 40.
*see [Installation Guide](http://docshield.kofax.com/RPA/en_US/11.3.0_5cdzhlgb3t/print/KofaxRPAInstallationGuide_EN.pdf) page 38 for Postgres environment variables*.  
### PostgreSQL version  
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Context useHttpOnly="true">
    <!-- Default set of monitored resources -->
    <WatchedResource>WEB-INF/web.xml</WatchedResource>
    <Resource name="jdbc/kapow/kapplets"
        auth="Container"
        type="javax.sql.DataSource"
        initialSize="5"
        maxTotal="100"
        maxIdle="10"
        maxWaitMillis="-1"
        validationQuery="SELECT 1"
        testOnBorrow="true"
        testWhileIdle="true"
        username="postgres"
        password="admin"
        driverClassName="org.postgresql.Driver"
        url="jdbc:postgresql://localhost:5432/RPA_Kapplets"
        factory="org.apache.tomcat.jdbc.pool.DataSourceFactory"/>
    <Environment name="spring.datasource.jndi-name" value="jdbc/kapow/kapplets" type="java.lang.String" override="false"/>
    <Environment name="spring.jpa.database-platform" value="org.hibernate.dialect.PostgreSQL10Dialect" type="java.lang.String" override="false"/>
    <!-- OAuth-->
    <Environment name="kapplets.services.mc.connection.url" value="http://localhost:8080/ManagementConsole/" type="java.lang.String" override="false"/>
        <!-- url user can access with browser -->
    <Environment name="kapplets.services.mc.connection.oauth.kapplets-base-url" value="http://localhost:8080/kapplets" type="java.lang.String" override="false"/>
        <!-- url user can access with browser -->
    <Environment name="kapplets.services.mc.connection.oauth.mc-base-url" value="http://localhost:8080/ManagementConsole" type="java.lang.String" override="false"/>
    <Environment name="kapplets.services.execution.request.priority" value="MEDIUM" type="java.lang.String" override="false"/>
    <!-- PostgreSQL Database-->
    <Environment name="spring.datasource.username" value="postgres" type="java.lang.String" override="false"/>
    <Environment name="spring.datasource.password" value="admin" type="java.lang.String" override="false"/>
    <Environment name="spring.datasource.url" value="jdbc:postgresql://localhost:5432/RPA_Kapplets" type="java.lang.String" override="false"/>
    <Environment name="spring.datasource.driverClassName" value="org.postgresql.Driver" type="java.lang.String" override="false"/>
    <Environment name="spring.jpa.database-platform" value="org.hibernate.dialect.PostgreSQL10Dialect" type="java.lang.String" override="false"/>
    <Environment name="spring.quartz.properties.org.quartz.jobStore.driverDelegateClass" value="org.quartz.impl.jdbcjobstore.PostgreSQLDelegate" type="java.lang.String" override="false"/>
    <!--Timeouts-->
    <Environment name="kapplets.services.execution.watcher.timeout" value="190" type="java.lang.String" orderride="false"/>
    <Environment name="kapplets.services.execution.purge.timeout" value="365" type="java.lang.String" orderride="false"/>
</Context>
```
2. Restart Tomcat.
2. Open [Management Console/Admin/OAuthServer](http://localhost:8080/ManagementConsole/admin/o-auth-server)
3. Show and Copy the **Client Secret** into the clipboard.  
![image](https://user-images.githubusercontent.com/47416964/173615714-1fff5210-27f2-43aa-9d81-7ad8b7b08b1c.png)  
3. Open Kapplets [http://localhost:8080/kapplets](http://localhost:8080/kapplets). You will see **Kapplets OAuth client secret is not set**.  
![image](https://user-images.githubusercontent.com/47416964/173615894-a14f17ca-a8b6-4ea6-969c-aa26efcb243a.png)  
4. Click **If you are an administrator...**  
![image](https://user-images.githubusercontent.com/47416964/173616051-3a9d5225-5b9d-4437-88df-c809cdc9950c.png)  
5. Paste the Client Secret and click **Update**.  
![image](https://user-images.githubusercontent.com/47416964/173616232-37b37fdd-8f3c-4dcb-a98a-2e7b080d830c.png)
5. Success! You are now logged into Kapplets.  
![image](https://user-images.githubusercontent.com/47416964/173616372-54c41fa7-3f84-4fae-b6d1-73cfedbe409e.png)
4. If Kapplets fails to run look at the log in **C:\Program Files\Apache Software Foundation\Tomcat 9.0\logs\tomcat9-stdout.YYYY-MM-DD.log**.