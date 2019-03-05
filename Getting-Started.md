## Requirements:
Visual Studio 2017
.Net Core 2.2 SDK
Azure account

## Clone or download

## Create Database

## Create Auth App Service

## Create Media App Service

## Create Progeny App Service

## Create Web App Service

## Create X509 certificate

## Update Constants.cs in each project

## Update User Secrets in each project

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
