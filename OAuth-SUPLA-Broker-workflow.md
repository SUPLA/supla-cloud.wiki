# Glossary
| Term | Definition |
| ------------- |-------------|
| clientId | Identifier of any OAuth application that is created in SUPLA Cloud. |
| public OAuth Client | Application that was accepted by supla.org administrator and can be authenticated in any registered Target Clouds via Broker Cloud, because it is registered in the Autodiscover. |
| mapped clientId | An identifier of the public OAuth Client in Target Cloud (can be different that the identifier of the same public OAuth Client in the Autodiscover) |
| Autodiscover | A service [implemented outside SUPLA Cloud](https://github.com/SUPLA/supla-autodiscover) that is responsible for the following. <ol><li>Maintaining the list and giving a target svrX official server for the given e-mail address; this happens automatically during registration and authentication.</li><li>Storing a list of public OAuth Clients. Public OAuth clients are managed by the supla.org administrator.</li><li>Registering new Target Clouds and issuing the authorization tokens for them. Registering new Target Cloud can be done in a special form in any Broker Cloud by any user.</li><li>Generating a mapped clientId and secret for given registered Target Cloud. This action can be issued only by a Broker Cloud, during the first authentication attempt to the given client and Target Cloud.</li><li>Returning a mapped clientId for given clientId and Target Cloud. The query might come from any Broker Cloud or an authorized Target Cloud (query about itself).</li><li>Returning a mapped clientId, secret, redirect URIs, client name and description for given clientId and Target Cloud. The query might come from any Broker Cloud or an authorized Target Cloud (query about itself).</li></ol> |
| Broker Cloud | A SUPLA Cloud instance that knows where the Autodiscover is, and the Autodiscover accepts Broker connections from this. Technically, every SUPLA Cloud instance is capable of acting as a Broker Cloud, but the Autodiscover will accept clientId/secret pair generation requests only from very strict list of SUPLA Clouds. To make it simple, Broker Cloud is any svrX SUPLA Cloud official instance. |
| Target Cloud | A SUPLA Cloud instance that has been registed in the Autodiscover via special form available in Broker Cloud. Broker Cloud will communicate with the Target Cloud when authorization any Public OAuth client according to the workflow presented below. Every Broker Cloud may act as the Target Cloud, too, if the authorizing user has an account on any official svrX SUPLA Cloud instances. |


# I. Acquiring the authCode with the Broker

1. External app tries to authenticate in the Broker Cloud with the following URL: `GET https://cloud.supla.org/auth/v2/auth?client_id=XXX&redirect_uri=http://externalapp.com/auth&response_type=code&scope=account_r`
2. Broker Cloud checks if `XXX` clientId exists in the database.
    1. If it does, it means that we reached the Target Cloud so the "normal" OAuth process begins. If the user authenticates successfully and grants the application, the `authCode` is sent back to the `redirect_uri` provided in the authorization URL. AuthCode contains the Target Cloud encoded inside. We quit this workflow.
    1. If it does not exist:
        1. If the instance is authorized in the broker (i.e. user has registered it in the broker and paired via given authorization token), it queries the broker, using the given authorization token, whether it contains such clientId for its address. If it has just been created (step 4.i.a), the broker responds with clientId, secret, redirect URIs, client name and the instance creates a new OAuth client with given data and `ADMIN` type. Now we fall into 2.i. For security reasons, it should not be possible to query for the secret again.
        1. If the instance is not authorized in broker or broker did not issue a clientId/secret pair and the application has configured the `supla_oauth_broker_url` setting (this makes sense only for "our" instances svrX), the application renders a special broker-login form, that contains only username and a checkbox "custom SUPLA Cloud server". If user selects this checkbox, he must provide a custom domain name or IP address that points to his own SUPLA Cloud instance (we requie SSL here, so only a domain/IP).
        1. If neither of above succedeed, the standard error when invalid clientId is given should be returned to the user and we quit this workflow.
3. User fills the username and (possibly) the SUPLA Cloud domain/IP and submits. SUPLA Cloud finds an appropriate address of the target SUPLA Cloud instance (either by autodiscovering the user by username or by using the address to the custom instance provided).
4. The obtained target SUPLA Cloud address and client id requested by the app are used to query the SUPLA OAuth Broker to find out if there is a registered server with this domain name/IP.
    1. If it does, the SUPLA OAuth Broker returns clientId for the same application in the target instance (without secret!). The clientId is sent to the browser. 
        1. If the clientId does not exist at the query moment, but the server is registered in the Broker (i.e. this is the 1st time someone tries to authorize this app in this server), the clientId and secret are generated now. The target instance will query for them in a moment (2.ii.a).
    1. If it does not, the Broker returns 404 and an appropriate message is displayed to the user. We are back to 2.ii.b.
5. The browser receives the target clientId (e.g. `YYY`). Browser redirects to the target instance with new clientId and all of the remaining parameters unchanged: `GET https://OBTAINED_CLOUD_ADDRESS/auth/v2/auth?client_id=YYY&redirect_uri=http://externalapp.com/auth&response_type=code&scope=account_r`. With such request, the target SUPLA Cloud instance falls into 2.

# II. Acquiring the access token with the given authCode

1. External app tries to use the received `authCode` (e.g. `AAA`) to obtain a token. It sends a normal request for this: `POST https://cloud.supla.org/oauth/v2/token` with the POST data `client_id=XXX&client_secret=SS1&redirect_uri=http://externalapp.com/authorize&grant_type=authorization_code&code=AAA`
1. SUPLA Cloud checks if given AuthCode belongs to the current instance by decoding the target SUPLA Cloud instance domain name/IP.
    1. If it does, "normal" AuthCode checking and issuing token takes place. It contains the target server address encoded inside. The access token is or is not issued based on the authCode validitiy. Appropriate response is returned. We quit this workflow. 
    1. If it does not, it queries the Broker, passing client id (`XXX`), secret (`SS1`) and decoded cloud domain name/IP.
    1. If the authCode is invalid (syntactially), the error is returned. We quit the workflow.
1. SUPLA OAuth Broker verifies if the clientId and secret match. 
     1. If they do not match, Broker returns a 403 error. This error is passed through to the calling app. We quit the workflow.
     1. Otherwise, Broker returns target clientId and target client secret (because we asked for it), e.g. `SS2`
1. SUPLA Cloud uses the target clientId, target secret and the authCode to issue a token. It executes a API-API query to the target SUPLA Cloud instance: `POST https://OBTAINED_CLOUD_ADDRESS/oauth/v2/token` with the POST data `client_id=YYY&client_secret=SS2&redirect_uri=http://externalapp.com/authorize&grant_type=authorization_code&code=AAA`
1. The target Cloud instance falls into 2.i. Its response is being forwarded to the calling app.

# III. Acquiring the access token with the given refresh token

This is achieved in the same way as II, because the refresh token has target SUPLA Cloud instance URL encoded inside, too.