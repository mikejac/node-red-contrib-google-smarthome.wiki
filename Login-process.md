These are the usual log messages during account linking process as of version 0.4.2..
So in case of problems you can compare where it fails.

Logs are taken with username/password authentication. Step 2 differs if you use Google login.

**Step 1: User selects our service in the app, login page is loaded:**
```
2023-02-04T21:27:34.927213547Z HttpAuth:httpAuthRegister(GET /oauth) query {"response_type":"code","client_id":"XXXXX","redirect_uri":"https://oauth-redirect.googleusercontent.com/r/demoproject","state":"XXXXX"}
2023-02-04T21:27:34.927757814Z HttpAuth:httpAuthRegister(GET /oauth) User is not logged in, showing login page
2023-02-04T21:27:34.939690124Z GET /oauth?response_type=code&client_id=XXXXX&redirect_uri=https://oauth-redirect.googleusercontent.com/r/demoproject&state=XXXXX 200 12.108 ms - 7843
2023-02-04T21:27:35.677541685Z GET /favicon.ico 404 8.334 ms - 150
```

**Step 2: User submits login form, we generate an auth code and redirect the user to Google:**
```
2023-02-04T21:27:53.169897143Z HttpAuth:httpAuthRegister(POST /oauth): body = {"username":"XXXXX","password":"XXXXX","client_id":"XXXXX","redirect_uri":"https://oauth-redirect.googleusercontent.com/r/demoproject","state":"XXXXX","response_type":"","id_token":""}
2023-02-04T21:27:53.173142901Z HttpAuth:httpAuthRegister(POST /oauth): Local login
2023-02-04T21:27:53.174587005Z HttpAuth:handleUserAuth(): login successful
2023-02-04T21:27:53.177090581Z HttpAuth:handleUserAuth(): authCode generated successfully (authCode = XXXXX)
2023-02-04T21:27:53.177365371Z HttpAuth:handleUserAuth(): redirecting to Google at https://oauth-redirect.googleusercontent.com/r/demoproject?code=XXXXX&state=XXXXX
2023-02-04T21:27:53.194525456Z POST /oauth 302 38.492 ms - 1634
```

**Step 3: Google calls our service to exchange the auth code into an access token.**
```
2023-02-04T21:27:54.163527699Z HttpAuth:httpAuthRegister(/token): query = {}
2023-02-04T21:27:54.163696708Z HttpAuth:httpAuthRegister(/token): body = {"grant_type":"authorization_code","code":"XXXXX","redirect_uri":"https://oauth-redirect.googleusercontent.com/r/demoproject","client_id":"XXXXX","client_secret":"XXXXX"}
2023-02-04T21:27:54.165998150Z Auth:exchangeAuthCode(): user = xxx
2023-02-04T21:27:54.170767282Z HttpAuth:handleAuthCode(): respond success; token = {"token_type":"bearer","access_token":"XXXXX","refresh_token":"XXXXX","expires_in":600}
2023-02-04T21:27:54.174421319Z POST /token 200 12.680 ms - 165
```

**Step 4: Google calls our service with a SYNC request to get a list of our devices, we answer with that list.**
```
2023-02-04T21:27:55.998730062Z HttpActions:httpActionsRegister(/smarthome): request.headers = {"host":"example.com:3001","user-agent":"Mozilla/5.0 (compatible; Google-Cloud-Functions/2.1; +http://www.google.com/bot.html)","content-length":"79","accept-encoding":"gzip, deflate, br","authorization":"Bearer XXXXX","content-type":"application/json;charset=UTF-8","google-assistant-api-version":"v1","x-forwarded-for":"66.102.9.29","x-forwarded-host":"example.com:3001","x-forwarded-proto":"https"}
2023-02-04T21:27:55.999070112Z HttpActions:httpActionsRegister(/smarthome): reqdata = {"inputs":[{"intent":"action.devices.SYNC"}],"requestId":"XXXXX"}
2023-02-04T21:27:55.999408391Z HttpActions:httpActionsRegister(/smarthome): user: XXXXX
2023-02-04T21:27:55.999770055Z HttpActions:httpActionsRegister(/smarthome): SYNC
2023-02-04T21:27:56.001630041Z HttpActions:_sync()
2023-02-04T21:27:56.004648770Z HttpActions:_sync(): response = [... a long JSON string with all our devices ...]
2023-02-04T21:27:56.008243796Z POST /smarthome 200 10.751 ms - 3320
```

**Step 5: Google sends a QUERY to query the state of our devices:**
```
2023-02-04T21:28:02.625773200Z HttpActions:httpActionsRegister(/smarthome): request.headers = {"host":"example.com:3001","user-agent":"Mozilla/5.0 (compatible; Google-Cloud-Functions/2.1; +http://www.google.com/bot.html)","content-length":"781","accept-encoding":"gzip, deflate, br","authorization":"Bearer XXXXX","content-type":"application/json;charset=UTF-8","google-assistant-api-version":"v1","x-forwarded-for":"66.102.9.25","x-forwarded-host":"example.com:3001","x-forwarded-proto":"https"}
2023-02-04T21:28:02.626032469Z HttpActions:httpActionsRegister(/smarthome): reqdata = {"inputs":[{"intent":"action.devices.QUERY","payload":{"devices":[{"customData":{"accessToken":"XXXXX","clientId":"7f2d8a55.f751d4","httpPathPrefix":"/","httpPort":13003},"id":"c47b7c640826542b"},{"customData":{"accessToken":"XXXXX","clientId":"7f2d8a55.f751d4","httpPathPrefix":"/","httpPort":13003},"id":"366f093e85c829fc"},{"customData":{"accessToken":"XXXXX","clientId":"7f2d8a55.f751d4","httpPathPrefix":"/","httpPort":13003},"id":"475525b40c0b1b0f"},{"customData":{"accessToken":"XXXXX","clientId":"7f2d8a55.f751d4","httpPathPrefix":"/","httpPort":13003},"id":"b76741bf0dbdeca7"}]}}],"requestId":"XXXXX"}
2023-02-04T21:28:02.627046733Z HttpActions:httpActionsRegister(/smarthome): user: XXXXX
2023-02-04T21:28:02.628633909Z HttpActions:httpActionsRegister(/smarthome): QUERY
2023-02-04T21:28:02.629608433Z HttpActions:_query()
2023-02-04T21:28:02.630884622Z Device:getStates(): deviceIds = ["c47b7c640826542b","366f093e85c829fc","475525b40c0b1b0f","b76741bf0dbdeca7"]
[... some lines with device states ...]
2023-02-04T21:28:02.639007376Z HttpActions:_query(): deviceStates = [... JSON string with data about our devices ...]
2023-02-04T21:28:02.642729224Z POST /smarthome 200 18.420 ms - 460
```