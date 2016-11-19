# Oauth 1.0
See: http://www.cubrid.org/blog/dev-platform/dancing-with-oauth-understanding-how-authorization-works/


# OAuth 2.0
No signatures needed

*With information from:*

https://aaronparecki.com/2012/07/29/2/oauth2-simplified

https://www.digitalocean.com/community/tutorials/an-introduction-to-oauth-2

*See also:*

https://hueniverse.com/2010/09/15/oauth-2-0-without-signatures-is-bad-for-the-web/

## Roles
1. **Resource server** The Server that authenticates the user stores their information.
2. **Resource owner:**  The user who has an account on the Resource server.
3. **Client:** The third-party application that wants to access the user's info on the Resource server, on behalf of the info owner.

## Steps
1. Client application must be registered on the Resource server. It gets a *Client id* and a *Client secret* It also sets the Redirect URI which will be used to redirect authenticated user's back to the third-party app. The Redirect URI must be protected by TLS (HTTPS)
2. The protocol flow is:
 * **Request**
 
  1. The Client application requests authorization to access service resource fom the user.
  2. If the user authorized the request, the application receives an **authorization grant**.
  3. The application requests an access token from the authorization server (API) by presenting authentication of its own identity, and the authorization grant
  4. If the application identity is authenticated and the authorization grant is valid, the authorization server (API) issues an access token to the application. Authorization is complete
 
 * **Usage**
 
  5. The application requests the resource from the resource server (API) and presents the access token for authentication
  6. If the access token is valid, the resource server (API) serves the resource to the application
 
## Grant types
The actual flow differs depending on the type of *authorization grant*. OAuth 2.0 provides serveral grant types for different use cases. The grant types defined are:

1. **Authorization code:** Used for apps running on a web server. 
2. **Implicit:** For browser based or mobile apps
3. **Password:** For logging in with username and password
4. **Client credentials:** For applications access

### 1. Authorization code
Apps that have a backend written in a server-side language that run on the server where the code is not available to the public

1. Create a Log In link sending the user to: 

 ```
 https://oauth2server.com/auth?response_type=code&client_id=CLIENT_ID&redirect_uri=REDIRECT_URI&scope=photos`
 ```
 A screen saying "The "client" app would like to access your basic information and photos Allow/Deny"
2. If the user clicks *Allow*, the service redirects the user back to the Client site with an **authorization code**:

 ```
 https://oauth2client.com/cb?code=AUTH_CODE_HERE
 ```
3. The client server exchanges the auhtorization code for an access token:

 ```
 POST https://api.oauth2server.com/token
    grant_type=authorization_code&
    code=AUTH_CODE_HERE&
    redirect_uri=REDIRECT_URI&
    client_id=CLIENT_ID&
    client_secret=CLIENT_SECRET
 ```
 4. The server replies with an access token
 
 ```json
 {
    "access_token":"RsT5OjbzRn430zqMLgV3Ia"
 }
 ```
 or there was an error:
  ```json
 {
    "error":"invalid_request"
 }
 ```
 
### 2.1 Implicit (Browser-based apps)
Browser-based apps run entirely in the browser after loading the source code from a web page. Since the entire source code is available to the browser, they cannot maintain the confidentiality of their client secret, so the secret is not used in this case.

1. Create a Log In link sending the user to: 

 ```
 https://oauth2server.com/auth?response_type=token&client_id=CLIENT_ID&redirect_uri=REDIRECT_URI&scope=photos
 ```
 A screen saying "The "client" app would like to access your basic information and photos Allow/Deny"
2. If the user clicks *Allow*, the service redirects the user back to the Client site with an **access token**:

 ```
 https://oauth2client.com/cb#token=ACCESS_TOKEN
 ```
 At this point, some Javascript code can pull out the access token from the fragment (the part after the #) and begin making API requests.

 If there was an error, you will instead receive an error code in the URI fragment, such as:
 ```
 https://oauth2client.com/cb#error=access_denied
 ```

### 2.2 Implicit (Mobile apps)
Like browser-based apps, mobile apps also cannot maintain the confidentiality of their client secret. Because of this, mobile apps must also use an OAuth flow that does not require a client secret.

1. Create a "Log in" button sending the user to either the native app of the service on the phone, or a mobile web page for the service.
 If the user has the native app from facebook (the resource provider):
 ```
 fbauth2://authorize?response_type=token&client_id=CLIENT_ID&redirect_uri=REDIRECT_URI&scope=email
 ```
 Else, launch a mobile browser:
 ```
 https://facebook.com/dialog/oauth?response_type=token&client_id=CLIENT_ID&redirect_uri=REDIRECT_URI&scope=email
 ```
 A screen saying "The "client" app would like to access your basic information and photos Allow/Deny"
2. After clicking "Allow", the user will be redirected back to your application by a URL like:

 ```
 fb00000000://authorize#token=ACCESS_TOKEN
 ```
 The mobile application can parse out the access token from the URI and begin using it to make API requests.
 
### 3. Password
OAuth 2 also provides a "password" grant type which can be used to exchange a username and password for an access token directly. Since this obviously requires the application to collect the user's password, it should only be used by apps created by the service itself. For example, the native Twitter app could use this grant type to log in on mobile or desktop apps.

1. To use the password grant type, simply make a POST request like the following:
 ```
 POST https://api.oauth2server.com/token
    grant_type=password&
    username=USERNAME&
    password=PASSWORD&
    client_id=CLIENT_ID
 ```
 The server replies with an access token in the same format as the other grant types.

### 4. Application access
In some cases, applications may wish to update their own information such as their website URL or application icon, or they may wish to get statistics about the users of the app. In this case, applications need a way to get an access token for their own account, outside the context of any specific user. OAuth provides the client_credentials grant type for this purpose.

1. To use the client credentials grant type, make a POST request like the following:
 ```
 POST https://api.oauth2server.com/token
    grant_type=client_credentials&
    client_id=CLIENT_ID&
    client_secret=CLIENT_SECRET
 ```
 You will get an access token response in the same format as the other grant types.