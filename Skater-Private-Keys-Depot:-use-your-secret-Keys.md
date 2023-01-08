Rustemsoft presents a modern key management system that provides cloud data encryption approaches to secure your data keys.

A usual problem for developers is managing secret keys used to protect communication between applications and services. Skater Private Keys that are managed identically, rule out the need for developers to manipulate with these credentials.

App developers can safely add the keys into Skater Private Keys Depot, and then apps can access Skater Private Keys Depot to retrieve stored credentials. Managed Private Keys Depot provide an automatically managed secret Key in Skater Private Keys Depot for applications to use when connecting to specific resources. Applications can use managed Skater Depot to obtain Keys without having to manage any credentials.

First, we must warn that Skater Private Keys Depot system is useful for .NET apps only. You can manage keys by using online interface. Also, you can manipulate your stored keys inside your application source code. Let’s take a look at the online interface.

As you can see at the figure above there are several parameters that represents each Key in Depot.

Name Name identifier of the Key. The Name uniquely identifies a key in Private Keys Depot. Must be no longer than 128 characters. Accepts alphanumeric characters and the _ char only. The names must be unique and do not start with a number.

Key Key itself. The value cryptographically encoded. Must be no longer than 1024 characters.

Description Description of the Key. Optional parameter. Must be no longer than 512 characters.

Password Key's password of cryptographic encryption for internal system usage. Must be no longer than 128 characters.

Crypto Algorithm Key's cryptographic algorithm name. The algorithm is used to encrypt data and provide confidentiality. Depot offers to select an algorithm that will be used for Key encryption. Take one of 3 listed algorithm names:

"Symmetric Block Cipher - AES-256",

"Three-Key Triple DES", or

"Hash Functions - SHA-256"

Created Date and time when the Key first created. Read-only, system generated value

Updated Date and time when the Key last updated. Read-only, system generated value

The interface is useful to modify a key. That defined key then can be easily added, modified, and read to/from Keys Depot within your .NET application.

NOTE. If the updated Key is already in use, before delete or modify it, you must update your application that retrieves it from Skater Private Key Depot. Otherwise, your app will wrongly call the deleted Key or if it’s modified will retrieve a logically wrong value.

After you done your key modification, it will be cryptographically encrypted and stored onto Depot cloud server. The key value can be retrieved programmatically through your .NET applications by using special Skater Private Keys Depot API library. You can reference that dll into your .NET app by using Nuget Package Manager Console within Visual Studio. To make reference to Skater.Cloud.Vault.dll use this command within the Package Manager Console:

NuGet\Install-Package Skater.Cloud.Vault -Version 1.9.1.3

How to modify your stored keys inside your application source code? Let’s suggest you have some application with the below Windows app interface.

When you click on ‘Update Key’ button it will run the following event-procedure in the code behind:

Skater.Cloud.Vault.KeysDepot class methods require Certificate IV to be passed as the first parameter. Get the Certificate IV (Initialization Vector) to copy-paste into your application source codes by going to your account online interface. Click the ‘Get Certificate IV’ button there to obtain the Certificate IV.

To learn more how to implement Skater.Cloud.Vault.KeysDepot in .NET apps download GitHub repository that demonstrates Private Keys Depot and a custom .NET Windows Forms application integration: [GitHub - Rustemsoft/Private_Keys_Depot_WindowsForms: This sample project demonstrates Private Keys Depot and a custom .NET Windows Forms application integration. It shows how to create a Private Key, get all Keys and modify them, and then delete a specified Key in the Depot.](https://github.com/Rustemsoft/Private_Keys_Depot_WindowsForms)

Learn more about Skater Private Keys Depot: [Learn more about Skater Private Keys Depot](https://qr.ae/prKg7h)