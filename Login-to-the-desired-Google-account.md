In order to send requests to the Google People API, a login with **OAuth2** authentication to 
the desired Google account with the needed scope is required.

## The code flow for the login, authentication, using the API and refresh access token
![oauth_flow.jpg](./images/oauth_flow.jpg)
1. User Starts the web application.
2. The application build an *google auth URL* using the *client-id* and specifies the needed scope.  
   The browser have to be redirected to this URL.
3. The google auth URL shows a login page where the user
   - has to enter/select the google account and login
   - needs to give consent to the requested scope
4. User authentictes and gices consent.
5. After a successfull login and consent, the browser is redirected to the configured *redirect-URI*
   of your web application and pass an authentication code. **(if the redirect URI is not available, 
   the authentication failes and the generated authentication code is invalid!)**.
6. The web application sends a HTTP request to the *google token URI* usinf the received code, the 
   *client-ID* **and** the *client-secret* to fetch access- and refresh token.
7. On success, the web application get the tokens and save both.
8. Access the API resources.
9. After the access token has expired, the web application can send a request for a new access token 
   using the refresh token (or can simply perform a new login - which will certainly annoy the user...).
10. The application can decide (or ask the user...), how long the refresh-token is saved (keeped loggin until...).
