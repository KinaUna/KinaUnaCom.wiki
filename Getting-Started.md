## Requirements:
* [Visual Studio 2017](https://www.visualstudio.com/downloads/)
* [.Net Core SDK 2.2](https://www.microsoft.com/net/download/dotnet-core/2.2)
* [Azure Account](http://azure.microsoft.com)
* SMTP mail account for emails.

## Naming
Pick a name for your site. In the following replace [SiteName] with your site's name.

## Clone or download
Clone or download the repository.

## Create Databases
3 Databases are needed: Auth, Media and Progeny.

Auth is for keeping user accounts as well as authorization and authentication data.
Media is for image and video data.
Progeny is for the rest.

These instructions are for Azure SQL databases, if you know what you are doing you can use another SQL database host.

If you know how to use Azure PowerShell, you can create the databases from the CreateDatabases.ps1 script in the AzurePowerShell project folder. You will need to enable "Allow access to Azure services" in the firewall settings for the database server when it is created.

If you don't want to use PowerShell, go to the Azure Portal: [portal.azure.com](https://portal.azure.com)

For each database:
* Click "Create a resource".
* Go to Databases, then select SQL Database.
* Select a subscription and resource group (or create a new one).
* Enter a database name (i.e. "[SiteName]progeny", "[SiteName]auth", "[SiteName]media" and select or create a new server.
* If you select create new: Enter a server name, admin login and password. Select a location and enable "Allow Azure services to access server".
* Configure the database compute and storage options. 
* Click "Next: Additional settings".
* Click "Next: Tags". Enter any tags you want to associate with the database.
* Click "Next: Review + Create".
* Click "Create" to complete the database creation.

When the databases are created you need to set the firewall, to allow access from your development computer.

In the Azure portal go to SQL databases, then click on one of the databases created above.
Select "Set server firewall".

Enter a rule name. In Start IP and End IP enter you IP address (just google "what is my ip" if you don't know).
Click Save.

## Create Blob Storage
Go to the Azure Portal: [portal.azure.com](https://portal.azure.com)

Click "Create a resource".

Select "Storage" and click on "Storage account".

Select a subscription and resource group (or create a new one).

Enter a name, i.e. "[SiteName]storage".

Select a location and performance.

For Account kind, select "Storage V2"and for Replication select "Locally-redundant-storage".

Click "Next: Advanced".

Click "Next: Tags".

Click "Next: Review + Create".

Click "Create".

When the resource is created go to it.

Under "Blob service" click "Blobs".

Click "+ Container", enter "contacts" as the name and select Private as the access level.

Click "Ok".

Do the same for "friends", "pictures", "profiles", and "progeny".

## Create Web App Service
Go to the Azure Portal: [portal.azure.com](https://portal.azure.com)

Click "Create a resource".

Select "Web" and click on "WebApp".

Select a subscription and resource group (or create a new one).

Enter a name, i.e. "[SiteName]web".

Select a subscription and Resource group.

Select Windows for OS (Most of the code works on Linux, but the timezone data are using Windows specific code).

Select Code for publish.

Select an App Service Plan and Application Application Insights.

Click "Create".

Go to the new resource when it has been created.

Click on "Application Settings".

For Web sockets, select On.

For HTTP Version, select 2.0.

In Application Settings add the following settings names and values:
- AuthenticationServer: https://[SiteName]auth.azurewebsites.net
- AuthenticationServerClientId: kinaunawebclient
- MediaApiServer: https://[SiteName]media.azurewebsites.net
- ProgenyApiServer: https://[SiteName]progeny.azurewebsites.net
Click "Save".

Go to Identity, under "System assigned" select On and click Save.

Go to SSL Settings, set HTTPS Only to On.

Go to CORS, add "https://[SiteName]web.azurewebsites.net"

## Create Auth App Service

Go to the Azure Portal: [portal.azure.com](https://portal.azure.com)

Click "Create a resource".

Select "Web" and click on "WebApp".

Select a subscription and resource group (or create a new one).

Enter a name, i.e. "[SiteName]auth".

Select a subscription and Resource group.

Select Windows for OS (Most of the code works on Linux, but the timezone data are using Windows specific code).

Select Code for publish.

Select an App Service Plan and Application Application Insights.

Click "Create".

Go to the new resource when it has been created.

Click on "Application Settings".

For HTTP Version, select 2.0.

In Application Settings add the following settings names and values:
- IsClusterEnv: False
- WebServer: https://[SiteName]web.azurewebsites.net
- WEBSITE_LOAD_CERTIFICATES: *

Click "Save".

Go to Identity, under "System assigned" select On and click Save.

Go to SSL Settings, set HTTPS Only to On.

Go to CORS, add "https://[SiteName]web.azurewebsites.net"

## Create Media App Service
Go to the Azure Portal: [portal.azure.com](https://portal.azure.com)

Click "Create a resource".

Select "Web" and click on "WebApp".

Select a subscription and resource group (or create a new one).

Enter a name, i.e. "[SiteName]media".

Select a subscription and Resource group.

Select Windows for OS (Most of the code works on Linux, but the timezone data are using Windows specific code).

Select Code for publish.

Select an App Service Plan and Application Application Insights.

Click "Create".

Go to the new resource when it has been created.

Click on "Application Settings".

For HTTP Version, select 2.0.

In Application Settings add the following settings names and values:
- AuthenticationServer: https://[SiteName]auth.azurewebsites.net
- AuthenticationServerClientId: kinaunamediaclient

Click "Save".

Go to Identity, under "System assigned" select On and click Save.

Go to SSL Settings, set HTTPS Only to On.


## Create Progeny App Service
Go to the Azure Portal: [portal.azure.com](https://portal.azure.com)

Click "Create a resource".

Select "Web" and click on "WebApp".

Select a subscription and resource group (or create a new one).

Enter a name, i.e. "[SiteName]progeny".

Select a subscription and Resource group.

Select Windows for OS (Most of the code works on Linux, but the image processing is using Windows specific code).

Select Code for publish.

Select an App Service Plan and Application Application Insights.

Click "Create".

Go to the new resource when it has been created.

Click on "Application Settings".

For HTTP Version, select 2.0.

In Application Settings add the following settings names and values:
- AuthenticationServer: https://[SiteName]auth.azurewebsites.net
- AuthenticationServerClientId: kinaunaprogenyclient

Click "Save".

Go to Identity, under "System assigned" select On and click Save.

Go to SSL Settings, set HTTPS Only to On.

## Set up Azure Cache for Redis
Go to the Azure Portal: [portal.azure.com](https://portal.azure.com)

Click "Create a resource".

Search for "Redis".

Select "Azure Cache for Redis".

Click "Create".

Enter a name (i.e. "[SiteName]"), select a subscription, resource group, location and pricing tier.

Click "Create"

## Set up Azure KeyVault
Go to the Azure Portal: [portal.azure.com](https://portal.azure.com)

Click "Create a resource".

Search for "Key Vault".

Click "Create".

Enter a name (i.e. "[SiteName]"), select a subscription, resource group and location.

Click "Create".

Go to the newly created resource when it is ready.

In Firewalls and virtual networks select "Selected networks".

Under Firewall select "All networks".
We will change this later to secure the vault.

Go to Secrets, add these secrets:
* AuthDefaultConnection: Database connection string for Auth database. In Azure portal go to your auth database, click on "Connection strings", copy the text in ADO.NET. Update the username and password.
* AuthenticationServerClientSecret: Identity Server secret
* BlobStorageKey: key for Azure storage. In Azure portal go to your storage account. Go to Access-keys. Copy the Key value in key1. 
* DataProtectionConnection: Database connection string for DataProtection data, you can use the Auth database for this. In Azure portal go to your auth database, click on "Connection strings", copy the text in ADO.NET. Update the username and password.
* MediaDefaultConnection: Database connection string for Media database. In Azure portal go to your media database, click on "Connection strings", copy the text in ADO.NET. Update the username and password.
* ProgenyDefaultConnection: Database connection string for Progeny database. In Azure portal go to your progeny database, click on "Connection strings", copy the text in ADO.NET. Update the username and password.
* SecretString: Identity Server secret
* SupportMailPassword: Password for your support email account.
* VapidPrivateKey: Key for push notifications, to be generated later.
* VapidPublicKey: Key for push notifications, to be generated later.
* WebDefaultConnection: Database connection string for Progeny database. In Azure portal go to your progeny database, click on "Connection strings", copy the text in ADO.NET. Update the username and password.
* X509ThumbPrint: Certificate thumbprint for X509 certificate, to be created in the next step.
* RedisConnection: Connection string for Redis cache. In Azure portal go to your Redis cache, click on "Access Key, copy the text in Primary connection string.

## Create X509 certificate 
To use this with Azure Web App a basic App Service Plan is a minimum requirement.

For certificate creation See: https://benjii.me/2017/06/creating-self-signed-certificate-identity-server-azure/


Upload the file to the Auth app.

Go to the auth app in Azure portal, then go to SSL Settings.

Select the Private Certificates tab, then click on "Upload Certificate".

When the file is uploaded you can copy the thumbprint value to the X509ThumbPrint key in Azure Key Vault.

## Update Constants.cs in the KinaUna.Data project
For the Here.com Id and code, go to [Here.com](https://www.here.com), create an account if you don't have one, then go to [Projects](https://developer.here.com/projects) to add a new project. You will need the JavaScript / Rest Id and code.


## Update User Secrets in each project
In each project you will find a file named user_secrets_template.json

For each project right click the project name, select "Manage User Secrets".

Copy the content of user_secrets_template.json for that project to the secrets file.

Update the values with the same values used for Azure Key Vault secrets.

## Update appsettings.json
For KinaUna.IDP, KinaUnaMediaApi, KinaUnaProgenyApi, KinaUnaWeb open the appsettings.json files:
Replace "kinaunademo" with [SiteName].

## Update links in JavaScripts
Find pwabuilder-sw.js in Web project's wwwroot folder. Change the urls for icon and badge. Change the name in body.

For both Web and IDP projects, in the wwwroot\js folder update gdpr.js, gdpr_da.js, gdpr_de.js, site.js, by replacing any reference to kinaunademoXXX.azurewebsites.net with your urls.

 
## Set up databases
If the KinaUna.IDP\Migrations folder contains any .cs files delete them.
 
Go to Package Manager Console in Visual Studio and enter these commands:

`add-migration InitialApplicationDbMigration -Project KinaUna.IDP -Context ApplicationDbContext`

`update-database -Project KinaUna.IDP -Context ApplicationDbContext`

`add-migration InitialProgenyDbMigration -Project KinaUna.IDP -Context ProgenyDbContext`

`update-database -Project KinaUna.IDP -Context ProgenyDbContext`

`add-migration InitialIdentityServerPersistedGrantDbMigration -Project KinaUna.IDP -Context PersistedGrantDbContext`

`update-database -Project KinaUna.IDP -Context PersistedGrantDbContext`

`add-migration InitialIdentityServerConfigurationDbMigration -Project KinaUna.IDP -Context ConfigurationDbContext`

`update-database -Project KinaUna.IDP -Context ConfigurationDbContext`

`add-migration InitialMediaDbMigration -Project KinaUna.IDP -Context MediaDbContext`

`update-database -Project KinaUna.IDP -Context MediaDbContext`

`add-migration InitialWebDbMigration -Project KinaUna.IDP -Context WebDbContext`

Comment out all the code in the Up() method, except the migrationBuilder.CreateTable() methods containing "PushDevices" and "WebNotificationsDb"

In the Package Manager Console enter this command:

`update-database -Project KinaUna.IDP -Context WebDbContext`


## Set Solution startup projects
Right click on the solution name, select "Set startup projects.."

Select "Multiple startup projects", then for KinaUna.IDP, KinaUnaMediaApi, KinaUnaProgenyApi and KinaUnaWeb select "Start".

Click OK.

## Update Publish profile
Update the Key Vault address in launchSettings.json for each project except KinaUna.Data.
- Replace https://kinaunademo.vault.azure.net with your key vault address.

Right click on the KinaUna.IDP project, select "Publish..."

Click on "New Profile..."

Select App Service, and choose "Select Existing".
Click on the arrow to the left of the "Cancel" button and select "Create profile".

Select your subscription, then select the Auth app service and click OK.

Click on "Add Key Vault", then click Yes to continue.

## Start the application (debug)
To set up the Identity Server database tables the application needs to run once.

Make sure that ResetIdentityDb is set to true in Constants.cs in the KinaUna.Data project.

Start debugging.

Once the website is up and running, stop debugging and change ResetIdentityDb back to false.

## Publish the projects
Right click on the KinaUna.IDP project, then select Publish.

Click Publish.

Right click on the KinaUnaMediaApi project, then select Publish.

Click Publish.

Right click on the KinaUnaProgenyApi project, then select Publish.

Click Publish.

Right click on the KinaUnaWeb project, then select Publish.

Click Publish.


If you get a HTTP "Error 502.5 - ANCM Out-Of-Process Startup Failure" error check your Azure Key Vault's firewall and access policies.

The access policies should list all 4 web apps. If any are missing add them manually.


## Create account for admin
Create an account using the email address you set for AdminEmail in Constants.cs:

Go to the website for the Web app. 

Click on "Login or Register", then click on "Register as a new user". 

Fill in the form, click "I agree to the terms listed below" and click the "Register" button.

When you get a 
## Generate Vapid Keys
Log in with the admin account.

Click on your user name in the menu, then go to "Push Notifications".

Click on the "Generate Keys" link.

Copy the keys to KinaUnaWeb's user secrets and to the Azure Key Vault (add a new version).

Republish the KinaUnaWeb project.
