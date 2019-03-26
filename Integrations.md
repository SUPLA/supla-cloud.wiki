# API documentation

Every SUPLA Cloud instance has its own interactive API documentation available at `/api/docs.html` URL. You will find link to these docs on My Account -> Integrations -> My OAuth apps page.

# OAuth Apps

SUPLA Cloud API implements [OAuth2 `authorization-code` flow](https://oauth.net/2/grant-types/authorization-code/).

OAuth apps allow to leverage SUPLA Cloud API. Every user that wants to use your app will be asked to authorize it. Provided that access has been granted by the user, your app will be given an `authCode` that you will use to issue an access token for the given user. Depending on the [scope](https://github.com/SUPLA/supla-cloud/wiki/OAuth-scopes) you ask for during the authorization, the token can be used to call different API endpoints.

OAuth URLs for official SUPLA Cloud for public applications:

* Authorization URL: `https://cloud.supla.org/oauth/v2/auth`
* Token URL: `https://cloud.supla.org/oauth/v2/token`

The access tokens are issued for approx 1 hour. In order to refresh the token without repeated user authorization, your app should ask for [offline access scope](https://github.com/SUPLA/supla-cloud/wiki/OAuth-scopes) and then use the [refresh token flow](https://oauth.net/2/grant-types/refresh-token/) to gain a new access and refresh token for that user. Refresh tokens are valid for approx 30 days.

## Local OAuth Apps

By default, the OAuth app you create in your account is local, i.e. is accessible only on the server that you have your account on. It may be either one of our official `svrX.supla.org` instances or your private server. In order to authenticate private application, you must point the authorization URL directly to the instance, e.g.:

* Authorization URL: `https://svr3.supla.org/oauth/v2/auth` or `https://yoursupla.yourraspberry.com/oauth/v2/auth`
* Token URL: `https://svr3.supla.org/oauth/v2/token` or `https://yoursupla.yourraspberry.com/oauth/v2/token`

The rest of the flow stays the same.

## Public OAuth apps

OAuth apps can be made public, i.e. available in the apps catalog. Such apps can be used in any SUPLA Cloud instance: official one and registered private SUPLA Clouds. Apps catalog is available at [https://cloud.supla.org/apps](https://cloud.supla.org/apps). If you want your application to be public and available for anyone, feel free to contact us with the application details and purpose. You will find the contact details at [https://supla.org](https://supla.org).

## Registering your private SUPLA Cloud

TODO

# Personal Access Tokens

Personal access tokens can be issued in the My Account -> Integrations -> Personal access tokens page. The token can be used in the same way as it would if issued by the OAuth2 flow. The main difference is that **they never expire** so it's very important to keep track of them and delete unused tokens as soon as you don't need them. The personal access token gives access to all of the selected scopes that you select when you create it.

# Token structure

Every SUPLA Cloud API token has two parts separated by dot `.` character. The first part is a randomized string. The second part contains a [base64](https://pl.wikipedia.org/wiki/Base64)-encoded URL address of the target API. This is because the official `https://cloud.supla.org` acts only as a broker for real target SUPLA Clouds (either official or private). Therefore, when communicating with the API you must point your requests directly to the issuer instance, not to the `cloud.supla.org` because your token will be rejected there even if it's valid.

Example token:

```
MjJjY2M2ZGZjZWZmZmUwZTM2ZDJlOTA1MDcxMTE4YjYwNTk5ODQ4ZDZmZjQyYTM0NzY3ZDBhODQzOTBmNDkwZg.aHR0cHM6Ly9zdnIzLnN1cGxhLm9yZw==
```

If you decode the URL part, you will find out that it has been issued by the `https://svr3.supla.org` and this is the
target SUPLA Cloud that will recognize it and allow its access.

Keep in mind that the OAuth2 flow always uses the `https://cloud.supla.org` for issuing and refreshing access tokens for public apps, regardles of the target SUPLA Cloud. This is achieved by implementing an [OAuth SUPLA Broker Workflow] (https://github.com/SUPLA/supla-cloud/wiki/OAuth-SUPLA-Broker-workflow) The encoded target URL should be used only after the access has been granted by cloud.supla.org.

# Token usage

The token should be sent in the `Authorization` header with a `Bearer` scheme. Example:

```
Authorization: Bearer MjJjY2M2ZGZjZWZmZmUwZTM2ZDJlOTA1MDcxMTE4YjYwNTk5ODQ4ZDZmZjQyYTM0NzY3ZDBhODQzOTBmNDkwZg.aHR0cHM6Ly9zdnIzLnN1cGxhLm9yZw==
```

# Example OAuth flow

We assume you have an OAuth app and you know its clientId `1_abc` and secret `XYZ` and that the redirect URI used for authorization is `https://your-app.com/authorize`.

1. You choose the required [scopes](https://github.com/SUPLA/supla-cloud/wiki/OAuth-scopes) you need to have in order for your integration to work correctly. Here we ask for `account_r iodevices_r channels_ea channels_r offline_access`. You prepare a button in your application (`Authorize` or something like that) that takes your users to the SUPLA Authorization URL:
  * if your app is public: 
    
        https://cloud.supla.org/oauth/v2/auth?client_id=1_abc&redirect_uri=https://your-app.com/authorize&state=123&response_type=code&scope=account_r%20iodevices_r%20channels_ea%20channels_r%20offline_access

  * if not, you should use your server host instead: 

        https://yoursupla.yourraspberry.com/oauth/v2/auth?client_id=1_abc&redirect_uri=https://your-app.com/authorize&state=123&response_type=code&scope=account_r%20iodevices_r%20channels_ea%20channels_r%20offline_access

  * in either way, the user will see an authentication form
    