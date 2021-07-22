# Service provider setup

## App registration

You will need to register an application and generate client identifiers on the service providers developers portal before being able to authorize the Linx service:

1. Log into the chosen service provider's developer console.
2. Register a new connected/oauth application.
3. Provide a 'Redirect' or 'Callback' url which is used to return the authorization code.
   
   To get this value without manually typing it out, make a request to the [CallbackURL operation](https://demo.api.linx.twenty57.net/linxauth/swagger/index.html?url=/linxauth/documentation/openapi.json#/OAuth%202.0%20flow/CallbackUrl) of your deployed Solution.

   This will return a string built up of the callback/redirect URL that you can then add to your app registration, for example:
   ```
   https://dev1.api.linx.twenty57.net/linxauth/callback
   ```
5. Select and add any access scopes if necessary. 
4. Save your app.
5. Generate a __Client Secret__.
1. Copy the client identifiers (Client Id and Client Secret) and update them on your Linx server instance ([see below](#server-configuration))

---
## Server configuration

Add the client identifiers to your Solutions config.

The Linx Solution is designed to use connection details for each of the service providers which are stored as JSON objects in files on the server drive. 

When adding a new app configuration i.e. Google, GitHub, Microsoft, you will need to create the necessary config file with your unique client identifiers.

1. On your main Linx Server dashboard, open the Solution, navigate to the __Config__ Project (Left menu > Projects > Config).
2. Locate the function specific to your service provider, i.e. the function _WriteConfigFileGithub_ is configured specifically for writing out the connection details for the Github API. 
3. Click  __Run Function__
4. Complete the missing input parameters:
   - _ClientId_ 
   - _ClientSecret_ 
   - _ClientScopes_: If the chosen scopes differ from the default Solution then update this value. *These scopes will need to be entered in the specified format specified in the service provider's documentation*.
4. Click __RUN FUNCTION__.

The service provider's new connection information will be written to a file on the server drive. 

---
# Service providers

The Linx solution has been setup to handle authentication with the below service providers:

- [Github](#github-api)
- [Microsoft Graph](#microsoft-graph-api)
- [Salesforce](#salesforce-api)
- [Google Cloud Platform](#google-cloud-api)

---

## Github API

### App registration
1. Navigate to your Github developer settings, [OAuth apps section](https://github.com/settings/developers).
2. Click __New OAuth App__
3. Complete the details, adding the redirect url like described in the [app registration](#app-registration) section of this wiki.
4. __Save__ the app.
4. __Generate a new client secret__.
5. Copy the Client Id and Client secret and configure the Linx Solution like described above.


### Implementation issues and considerations

#### User-Agent forbidden
A common issue that you may run into when working with the Github API is that you receive the below response:
```http
Response code: 403 (Forbidden)
Response Body:
Request forbidden by administrative rules. Please make sure your request has a User-Agent header
```

This is a specific issue with the Github API, more details on the solution can be found [here](https://github.com/request/request#custom-http-headers).

To resolve the issue, add the following as the `User-Agent` header when making requests to the Github API:
```http
Mozilla/5.0 (Windows NT 6.1) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/47.0.2526.111 YaBrowser/16.3.0.7146 Yowser/2.5 Safari/537.36
```

### Useful resources:

[![](https://img.shields.io/badge/-OAuth_Apps-white?style=flat-square&logo=github&logoColor=graywhite&labelColor=gray)](https://docs.github.com/en/developers/apps/building-oauth-apps)

[![](https://img.shields.io/badge/-Developer_console-white?style=flat-square&logo=github&logoColor=graywhite&labelColor=gray)](https://github.com/settings/developers)

[![](https://img.shields.io/badge/-Migrating_to_Github_apps_from_OAuth-white?style=flat-square&logo=github&logoColor=graywhite&labelColor=gray)](https://docs.github.com/en/developers/apps/getting-started-with-apps/migrating-oauth-apps-to-github-apps#understand-the-different-methods-of-authentication)

---

## Microsoft Graph API 

### App registration

1. Go to the [app registrations page](https://portal.azure.com/#blade/Microsoft_AAD_RegisteredApps/ApplicationsListBlade) on the Microsoft Azure Portal.
2. Click on __+ New Registration__.
3. Give the app a name.
4. For the Supported account types, select _Accounts in any organizational directory (Any Azure AD directory - Multitenant) and personal Microsoft accounts (e.g. Skype, Xbox)_.
5. In the __Redirect URI__ section, add the redirect/callback url to the cloud server, like described in the [app registration](#app-registration) section of this wiki.
6. Click __Register__.
7. Open the __Certificates & secrets__ tab from the left menu.
8. Under the Client secrets section, click __+ New client secret__.
9. Add a description and expiry length.
10. Click __Add__.
11. Copy and save the __Value__ of the new secret.
11. Copy the Application ID (Client ID) from the overview page along with the client secret and configure the Linx Server with the new identifiers, as described in the [server configuration](#server-configuration) section of this wiki.


### Implementation issues and considerations

#### Tenant and organizational access
The levels of access varies depending on the tenant type, read more [here](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-v2-protocols#endpoints). The default setup in this solution is 'common' which allows any user to be able to grant access but you can alter this when generating the necessary config file by altering the 'tenant id' input parameter during the [server configuration](#server-configuration).

### Useful resources:
[![](https://img.shields.io/badge/-Authentication_and_authorization_basics_for_Microsoft_Graph-white?style=flat-square&logo=microsoft&logoColor=graywhite&labelColor=F25022)](https://docs.microsoft.com/en-us/graph/auth/auth-concepts)

[![](https://img.shields.io/badge/-Azure_portal-white?style=flat-square&logo=microsoftazure&logoColor=graywhite&labelColor=007FFF)](https://apps.dev.microsoft.com/?referrer=https%3a%2f%2fstackoverflow.com%2f#/appList)



---



## Google Cloud APIs

### App registration

1. Navigate to your [Google developer console](https://console.cloud.google.com/apis/dashboard).
2. Create a new __Project__.
3. __Select__ the new project.
4. Open the __Library__ from the left menu.
5. Add and __enable__ and relevant APIs that you will interact with.
6. Navigate back to your main project dashboard.
7. Open the __Credentials__ tab from the left menu.
9. Click on __configure consent screen__.
10. Select the __External__ user type and add your list of test users while the app is in development (for more info read [here](https://support.google.com/cloud/answer/9110914?hl=en), then click __create__.
11. Complete the basic details and __continue__.
12. Add your scopes and __save and continue__.
8. From the main dashboard, open the __Credentials__ tab from the left menu. Click on __CREATE CREDENTIALS > OAuth Client ID__.
11. For the __Application type__, select _Web application_.
12. In the __Authorized redirect URIs__, add the redirect URL to the cloud server,  like described in the [app registration](#app-registration) section of this wiki.
13. Click __create__.
14. Copy or download your client id and client secret.
15. Configure the Linx Server with the new identifiers, as described in the [server configuration](#server-configuration) section of this wiki.


### Implementation issues and considerations

#### Scopes:
The Google APIs work as separate instances but share common scopes. When configuring the Linx solution with the app identifiers, you will need to update the ClientScopes input parameter to reflect your enabled APIs (a full list of scopes is available [here](https://developers.google.com/identity/protocols/oauth2/scopes))

### Useful resources:

[![](https://img.shields.io/badge/-Developer_console-white?style=flat-square&logo=google&logoColor=white&labelColor=4285F4)](https://console.cloud.google.com/apis/dashboard)

[![](https://img.shields.io/badge/-API_Reference-white?style=flat-square&logo=google&logoColor=white&labelColor=4285F4)](https://developers.google.com/drive/api/v3/reference)




[![](https://img.shields.io/badge/-Using_OAuth_2.0_to_Access_Google_APIs-white?style=flat-square&logo=google&logoColor=white&labelColor=4285F4)](https://developers.google.com/identity/protocols/oauth2)

[![](https://img.shields.io/badge/-OAuth_2.0_scopes-white?style=flat-square&logo=google&logoColor=white&labelColor=4285F4)](https://developers.google.com/identity/protocols/oauth2/scopes)


[![](https://img.shields.io/badge/-App_verification_FAQs-white?style=flat-square&logo=google&logoColor=white&labelColor=4285F4)](https://support.google.com/cloud/answer/9110914?hl=en)


[![](https://img.shields.io/badge/-OpenID_configuration-white?style=flat-square&logo=google&logoColor=white&labelColor=4285F4)](https://accounts.google.com/.well-known/openid-configuration)


---

## Salesforce API

### App registration

1. Login to your Salesforce instance.
2. Open up the __Setup__.
3. Navigate to Apps > __App Manager__ in the left menu.
4. Click __New Connected App__.
5. Complete the basic details.
6. Select __Enable OAuth Settings__
7. Add the callback URL, like described in the [app registration](#app-registration) section of this wiki.
8. Select your chosen scopes:
   - Access your basic information (id, profile, email, address, phone)
   - Full access (full)
   - Perform requests on your behalf at any time (refresh_token, offline_access)
9. Click __save__ & __continue__.
10. Allow 10 minutes for the changes to take effect.
10. In your apps overview page, look in down at the __API__ section for your client identifiers.
11. You will need to __Click to reveal__ the secret.
12. Copy the Consumer Key (Client ID) and Consumer Secret (Client Secret).
15. Configure the Linx Server with the new identifiers, as described in the [server configuration](#server-configuration) section of this wiki.


### Implementation issues and considerations
#### Request Urls
Requests made to the Salesforce API must use a unique URL which is based on their instance name. This name needs to be retrieved using the [Identity Url](https://help.salesforce.com/articleView?id=remoteaccess_using_openid.htm&type=0) from Salesforce. This identity url can be retrieved by [querying for user info](https://help.salesforce.com/articleView?id=sf.remoteaccess_using_userinfo_endpoint.htm&type=5) with the access token string.

#### Token expiry
Tokens expire every 10 minutes which is shorter than the usual. This means that Salesforce access tokens need to be refreshed at a regular interval. Due to the runtime design of the encryption, refreshing tokens without a user interaction is not possible currently so a user needs to keep this in mind.

### Useful resources:
[![](https://img.shields.io/badge/-Connected_Apps_and_OAuth_2.0-white?style=flat-square&logo=salesforce&logoColor=white&labelColor=17A0DB)](https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/intro_oauth_and_connected_apps.htm)

---

