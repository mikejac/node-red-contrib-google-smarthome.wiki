# Login process with Google Sign-In

- User chooses to link in the app
- The app opens https://example.com:3001/oauth?response_type=code&client_id=CLIENT_ID&redirect_uri=https://oauth-redirect.googleusercontent.com/r/PROJECT-NAME&state=STATE with a GET request in the browser
- HttpAuth::httpAuthRegister(), the GET handler for 'oauth' is called
- We answer with the login page (lib/frontend/login.html)
- Login page includes Google Client ID and loads JS from Google, which shows the "Sign in with Google" button
- User clicks the Sign-In button
- The app opens https://example.com:3001//oauth?response_type=code&client_id=CLIENT_ID&redirect_uri=https://oauth-redirect.googleusercontent.com/r/PROJECT-NAME&state=STATE with a POST request in the browser
- HttpAuth::httpAuthRegister(), the POST handler for 'auth' is called. This handler does:
    - verify client id and redirect URI
    - Extract id_token (long arbirtrary string form Google) from POST body and using the googleapis module, verifies the token. If successful, the answer from Google includes some user data of the Google user. We verify the email address from the user data against our authorized email addresses using Auth::isGoogleClientEmailValid().
    - We call HttpAuth::handleUserAuth(). This does:
        - Generate an auth code (random string, used as token)
        - Build a new redirect URI by taking the redirect URI sent by google in the POST request and attaching the parameters code (with the auth code) and state (with the state parameter we got earlier in the GET request
        - We answer with a redirect to the newly built redirect URI
- Browser in the Google Home app shows the redirect URI
 ... Opening the redirect URI fails with error 404