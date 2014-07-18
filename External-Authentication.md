External authentication is setup as per normal OWIN processes, however it is worth nothing that Google by default does not allow OAuth2 support so this call:

     app.UseGoogleAuthentication

will not work. You can however force it to work for testing by setting up your own Google app and getting a custom clientId and clientSecret. [Follow this guide](https://developers.google.com/accounts/docs/OAuth2Login#getcredentials)

There's a few tutorials out there on getting external auth setup, for example, this one for Facebook integration:

http://code.msdn.microsoft.com/windowsdesktop/MVC5-Authentication-App-b5200efd