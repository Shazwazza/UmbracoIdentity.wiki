##Normal OWIN startup configuration

```
//Single method to configure the Identity user manager for use with Umbraco
app.ConfigureUserManagerForUmbracoMembers<UmbracoApplicationMember>();

//Ensure owin is configured for Umbraco back office authentication
app.UseUmbracoBackOfficeCookieAuthentication(ApplicationContext.Current);
```

##Custom OWIN startup configuration

There are a 3 overloaded methods for: `ConfigureUserManagerForUmbracoMembers`:

### Default

This is the default one (used in above example)

     public static void ConfigureUserManagerForUmbracoMembers<T>(this IAppBuilder app,
            ApplicationContext appContext = null,
            IdentityEnabledMembersMembershipProvider membershipProvider = null)
            where T : UmbracoIdentityMember, new()

###Custom user store

A custom overload which is used if you want to supply your own custom UmbracoMembersUserStore
This can be handy if you need your user store to support more features than what is shipped
by default. 

Another common reason to use this method is if you want to have a custom IExternalUserStore
instance that stores external logins in your own custom db table instead of SQLCE. A custom
IExternalUserStore can be specified in the constructor of UmbracoMembersUserStore.

     public static void ConfigureUserManagerForUmbracoMembers<T>(this IAppBuilder app,
            UmbracoMembersUserStore<T> customUserStore,
            ApplicationContext appContext,
            IdentityEnabledMembersMembershipProvider membershipProvider = null)
            where T : UmbracoIdentityMember, new()

###Custom user manager

A custom overload allowing you to specify your own UmbracoMembersUserManager, doing
this will give you full control over customization

     public static void ConfigureUserManagerForUmbracoMembers<TManager, TUser>(this IAppBuilder app,
            ApplicationContext appContext,
            Func<IdentityFactoryOptions<TManager>, IOwinContext, TManager> userManager)
            where TManager : UmbracoMembersUserManager<TUser>
            where TUser : UmbracoIdentityMember, new()
