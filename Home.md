![ASP.Net Identity for Umbraco](https://raw.githubusercontent.com/Shandem/UmbracoIdentity/master/logo.png)

## Minimum requirements, installation and setup

[See the project home page](https://github.com/Shandem/UmbracoIdentity)

## Usage

Because this is using a different authentication mechanism than Umbraco normally uses, it means that a few of the MembershipHelper methods will not work, such as sign in/out. You will need to use OWIN to perform these methods. 
    
The Nuget install will install an MVC controller: `UmbracoIdentityAccountController` that contains all of the logic that the VS 2013 template has, except that the logic is updated to work nicely with Umbraco.

The Nuget install will also install some models and views. The models are basically the same as the VS 2013 template ones

## [External authentication](External-Authentication)

Info on external authentication like Google and Facebook auth.

## [Known issues/limitations](Known-Issues)