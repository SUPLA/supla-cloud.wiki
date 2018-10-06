1. External app tries to authenticate in the SUPLA Cloud with the following URL: `https://cloud.supla.org/auth/v2/auth?client_id=XXX&redirect_uri=http://externalapp.com/auth&response_type=code&scope=account_r`
2. SUPLA Cloud checks if `XXX` client exists in the database.
    1. If it does, the "normal" oauth process begins.
    1. If there is no `XXX` client here and the application has configured the supla_oauth_broker_url setting, the normal login form contains two extra radio buttons: [ ] supla.org account, [ ] custom SUPLA Cloud server. User has to choose the correct option and provide a full URL address to his own SUPLA Cloud instance when the second option is selected.
3. User fills the username and the password and sends it to the server. It then finds an appropriate address of the SUPLA Cloud instance (either by autodiscovering the user by username or by using the address to the custom instance provided).
4. The obtained target SUPLA Cloud address and client id requested by the app are used to call this method. It, in turn, queries the SUPLA OAuth Broker to find out if there is a registered server with this address and the requested app.
    1. If it does, the SUPLA OAuth Broker returns clientId for the same application in the target instance.
    1. If it does not, the Broker returns 404 and an appropriate message is displayed to the user.
5. Provided that the Broker has returned the mapping with clientId `YYY`, server now responds to the browser that it should send the username and password given by the user to the following address: `https://OBTAINED_CLOUD_ADDRESS/auth/v2/auth?client_id=YYY&redirect_uri=http://externalapp.com/auth&response_type=code&scope=account_r`
6. If the credentials are valid, the user is being authenticated and can authorize the app. If not, the error is being displayed, but the form does not contain the extra radio buttons (we fall into 2.a. here).
7. After the successfull authorization, target Cloud instance redirects user to the redirect_uri given in the authorization URL with the authCode (e.g. `AAA`). AuthCode contains the target server address encoded inside.
8. External app now tries to use this authCode to obtain a token, so it sends a request again: `https://cloud.supla.org/oauth/v2/token?client_id=XXX&client_secret=SS1&redirect_uri=http://externalapp.com/authorize&grant_type=authorization_code&code=AAA`
9. SUPLA Cloud check if given AuthCode is for the current instance.
    1. If it does, "normal" AuthCode checking and issuing token takes place.
    1. If it does not, it decodes the target SUPLA Cloud instance URL address from the code given. Then it uses this method again, passing client id (`XXX`), secret (`SS1`) and decoded cloud address.
10. SUPLA OAuth Broker verifies if the clientId and secret match.
     1. If they do not match, Broker returns a 403 error. This error is passed through to the calling app.
     1. Otherwise, Broker returns target clientId and target client secret (because we asked for it), e.g. `SS2`
11. SUPLA Cloud uses the target clientId, target secret and the authCode to issue a token: `https://OBTAINED_CLOUD_ADDRESS/oauth/v2/token?client_id=YYY&client_secret=SS2&redirect_uri=http://externalapp.com/authorize&grant_type=authorization_code&code=AAA`
12. The target Cloud instance falls into 9.a., issuing the token and redirecting to the external app.

 Issuing the token with a refresh token is achieved in the same way (points 8-12), because the refresh token has target SUPLA Cloud instance URL encoded inside, too.