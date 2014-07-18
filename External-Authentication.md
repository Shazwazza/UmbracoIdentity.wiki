Contains information about external login providers. This is not an extensive list, but providers pointers for a couple. External logins with UmbracoIdentity are the exact same principles as with standard ASP.Net Identity procedures.

##Google

Google by default does not allow OAuth2 support any longer without credentials, so this call

     app.UseGoogleAuthentication();

will not work. You can however force it to work for testing by setting up your own Google app and getting a custom clientId and clientSecret. [Follow this guide](https://developers.google.com/accounts/docs/OAuth2Login#getcredentials)

## Facebook

Here's an integration guide:

http://code.msdn.microsoft.com/windowsdesktop/MVC5-Authentication-App-b5200efd

You can create a FB app here:

https://developers.facebook.com/