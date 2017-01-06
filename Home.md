![ASP.Net Identity for Umbraco](https://raw.githubusercontent.com/Shandem/UmbracoIdentity/master/logo.png)

## Minimum requirements, installation and setup

[See the project home page](https://github.com/Shandem/UmbracoIdentity)

## Install

_Important note: Because this is using a different authentication mechanism than Umbraco normally uses, it means that a few of the `MembershipHelper` methods will not work, such as sign in/out. You will need to use OWIN to perform these methods._
    
The Nuget install will install an MVC controller: `UmbracoIdentityAccountController` that contains all of the logic that the Visual Studio template has, except that the logic is updated to work nicely with Umbraco.

The Nuget install will also install some models and views. The models are basically the same as the Visual Studio template ones and the views that are there can be used as examples on how to integrate everything in Umbraco.

## Umbraco Integration

### Member type updates

You must add these properties to your Member Types:

| Name          | Alias         | Type             | Mandatory | Show on profile | Member can edit |
| ------------- |---------------|-------           |----------:|----------------:|----------------:|
| Security Stamp| securityStamp | Umbraco.Textbox  |no         |no               |no               |

If you don't add these properties, you will end up with tons of warnings in your logs and things will not work properly.

### Quick start

The easiest way to demonstrate how this all can work is to

* The Nuget install has already created a view called '~/Views/Account.cshtml', be sure to copy/paste the markup in this view to Notepad temporarily
* Create a new Document Type, for this example we'll call it "Account"
* Let it create a template for you (this may overwrite the ~/Views/Account.cshtml content)
* If the ~/Views/Account.cshtml file has been overwritten, paste back in the contents of the file you saved earlier

* Create a Content item of this document type, publish it and view the result

The Account.cshtml file uses the AccountLayout.cshtml file as the layout and uses 'Foundation' as the css framework. The Account.cshtml file renders 5 main partial views:

When not logged in: 

* ~/Views/UmbracoIdentityAccount/Login.cshtml
* ~/Views/UmbracoIdentityAccount/ExternalLoginsList.cshtml
* ~/Views/UmbracoIdentityAccount/Register.cshtml

When logged in:

* ~/Views/UmbracoIdentityAccount/LoginStatus.cshtml
* ~/Views/UmbracoIdentityAccount/Profile.cshtml

There are other partial views in the ~/Views/UmbracoIdentityAccount folder which are used for other aspects of the Identity integration which you can browse.

## [External authentication](External-Authentication-(OAuth))

Info on external authentication like Google and Facebook auth.

## [Known issues/limitations](Known-Issues)

Some known issues and limitations and potential work arounds

## [Custom Startup/Configuration](Startup-Configuration)

Info on custom startup/configuration and specifying your own user store or user manager.