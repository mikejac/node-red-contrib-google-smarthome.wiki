# Program flows

These are the program flow for several actions. Not automatically updated, can be out of date.

## Login process

- User chooses to link in the app
- The app opens https://example.com:3001/oauth?response_type=code&client_id=CLIENT_ID&redirect_uri=https://oauth-redirect.googleusercontent.com/r/PROJECT-NAME&state=STATE with a GET request in the browser
- HttpAuth::httpAuthRegister(), the GET handler for 'oauth' is called
- We answer with the login page (lib/frontend/login.html)
- Login page opens
    - If user/password was configured, the login form is shown
    - If Google Sign In was configured, it loads JS from Google, which shows the "Sign in with Google" button
- User enters their credentials
    - If user/password was configured, user enters user/password and submits the form
    - If Google Sign In was configured, user clicks the Sign In button and completes the process. JS function handleCredentialResponse() is called. This function stores the id_token we got from Google in a hidden field and submits the form
- The submitted form sends a POST requests to https://example.com:3001//oauth?response_type=code&client_id=CLIENT_ID&redirect_uri=https://oauth-redirect.googleusercontent.com/r/PROJECT-NAME&state=STATE
- HttpAuth::httpAuthRegister(), the POST handler for 'oauth' is called. This handler does:
    - If user/password was configured:
        - Auth::isValidUser() is called to verify the credentials
    - If Google Sign In was configured:
        - verify client id and redirect URI
        - Extract id_token (token from Google) from POST body and verify the token using the googleapis module. As result, we get a verified email address of the user, which is compared against the configured address using Auth::isGoogleClientEmailValid().
- For both, HttpAuth::handleUserAuth() is called. This does:
    - Generate an auth code (random string, used as token)
    - Build a new redirect URI by taking the redirect URI sent by google in the POST request and attaching the parameters code (with the auth code) and state (with the state parameter we got earlier in the GET request
    - We answer with a redirect to the newly built redirect URI
- Browser in the Google Home app shows the redirect URI
 ... Opening the redirect URI fails with error 404