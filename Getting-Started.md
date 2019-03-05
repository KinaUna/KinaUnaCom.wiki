## Requirements:
* Visual Studio 2017
* .Net Core 2.2 SDK
* Azure account

## Clone or download
Clone or download the repository.

## Create Database
Go to the Azure Portal and create a new database.

## Create Blob Storage
Go to the Azure portal and create a new blob.

## Create Auth App Service
Go to the Azure portal and create a new app service.

## Create Media App Service
Go to the Azure portal and create a new app service.

## Create Progeny App Service
Go to the Azure portal and create a new app service.

## Create Web App Service
Go to the Azure portal and create a new app service.

## Create X509 certificate
See: https://benjii.me/2017/06/creating-self-signed-certificate-identity-server-azure/

## Update Constants.cs in each project

## Update User Secrets in each project
In each project you will find a file named user_secrets_template.json
For each project right click the project name, select "Manage User Secrets".
Copy the content of user_secrets_template.json for that project to the secrets file.
Update the values.

## Set up Azure KeyVault
KeyVault - Secrets:
* AuthDefaultConnection: Database connection string
* AuthenticationServerClientSecret: Identity Server secret
* BlobStorageKey: key for Azure storage
* DataProtectionConnection: Database connection string
* kuadmin
* MediaDefaultConnection: Database connection string
* ProgenyDefaultConnection: Database connection string
* SecretString: Identity Server secret
* SupportMailPassword: Password for mail server
* VapidPrivateKey: Key for push notifications
* VapidPublicKey: Key for push notifications
* WebDefaultConnection
* X509ThumbPrint: Certificate thumbprint

## Update pwabuilder-sw.js in Web project

## Update database(s).