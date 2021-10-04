These are the usual log messages during account linking process as of version 0.1.7.
So in case of problems you can compare where it fails.

Logs are taken with username/password authentication. Step 2 differs if you use Google login.

**Step 1: User selects our service in the app, login page is loaded:**
```
2021-09-10T05:36:30.826639032Z HttpAuth:httpAuthRegister(GET /oauth)
2021-09-10T05:36:30.862119145Z GET /oauth?response_type=code&client_id=XXXXX&redirect_uri=XXXXX&scope=openid+offline_access+profile+email&state=XXX 200 29.304 ms - 7981
2021-09-10T05:36:32.153786355Z GET /favicon.ico 404 7.156 ms - 150
```

**Step 2: User completes login, we give out an auth code to Google:**
```
2021-09-10T05:36:51.153016618Z HttpAuth:httpAuthRegister(POST /oauth): body = {"username":"","password":"","client_id":"XXXXX","redirect_uri":"XXXXX","state":"XXXXX","response_type":"","id_token":"XXXXX"}
2021-09-10T05:36:51.154152860Z HttpAuth:httpAuthRegister(POST /oauth): Google login
2021-09-10T05:36:51.961381883Z HttpAuth:httpAuthRegister(POST /oauth): email andreas@schusterandreas.de valid: true
2021-09-10T05:36:51.963063642Z HttpAuth:handleUserAuth(): login successful
2021-09-10T05:36:51.970128227Z HttpAuth:handleUserAuth(): authCode successful; authCode = 2XxaWTVBMfze87Uz2HkuG3KYYgsoVxPtnfd5Yv112ZDg
2021-09-10T05:36:52.001914461Z POST /oauth 302 929.289 ms - 1804
```

**Step 3: Google calls our service to exchange the auth code into an access token.**
```
2021-09-10T05:36:53.845580884Z HttpAuth:httpAuthRegister(/token): query = {}
2021-09-10T05:36:53.845986819Z HttpAuth:httpAuthRegister(/token): body = {"grant_type":"authorization_code","code":"XXXXX","redirect_uri":"XXXXX","client_secret":"XXXXX"}
2021-09-10T05:36:53.847938315Z Auth:exchangeAuthCode(): user = XXXXX
2021-09-10T05:36:53.854978265Z HttpAuth:handleAuthCode(): respond success; token = {"token_type":"bearer","access_token":"XXXXX","refresh_token":"XXXXX","expires_in":216000}
2021-09-10T05:36:53.860723537Z POST /token 200 24.716 ms - 168
```

**Step 4: Google calls our service to request a SYNC to get a list of our devices,, we answer with that list.**
```
2021-09-10T05:36:55.177830772Z HttpActions:httpActionsRegister(/smarthome): request.headers = {"host":"XXXXX:3001","user-agent":"Mozilla/5.0 (compatible; Google-Cloud-Functions/2.1; +http://www.google.com/bot.html)","content-length":"80","accept-encoding":"gzip, deflate, br","authorization":"Bearer XXXXX","content-type":"application/json;charset=UTF-8","google-assistant-api-version":"v1","x-forwarded-for":"XXXXX","x-forwarded-host":"XXXXX:3001","x-forwarded-port":"3001","x-forwarded-proto":"https","x-forwarded-server":"traefik","x-real-ip":"XXXXX"}
2021-09-10T05:36:55.178068583Z HttpActions:httpActionsRegister(/smarthome): request.headers.authorization = Bearer XXXXX
2021-09-10T05:36:55.178140927Z HttpActions:httpActionsRegister(/smarthome): reqdata = {"inputs":[{"intent":"action.devices.SYNC"}],"requestId":"11317413063764181378"}
2021-09-10T05:36:55.179997424Z HttpActions:httpActionsRegister(/smarthome): user: XXXXX
2021-09-10T05:36:55.180204610Z HttpActions:httpActionsRegister(/smarthome): SYNC
2021-09-10T05:36:55.181182155Z HttpActions:_sync()
2021-09-10T05:36:55.183159433Z HttpActions:_sync(): response = [... a long list with all my devices ...]
2021-09-10T05:36:55.187627266Z POST /smarthome 200 11.716 ms - 1989
```

**Step 5: Google sends a QUERY to query the state of our devices:**
```
2021-09-10T05:36:59.436842434Z HttpActions:httpActionsRegister(/smarthome): request.headers = {"host":"XXXXX:3001","user-agent":"Mozilla/5.0 (compatible; Google-Cloud-Functions/2.1; +http://www.google.com/bot.html)","content-length":"228","accept-encoding":"gzip, deflate, br","authorization":"Bearer XXXXX","content-type":"application/json;charset=UTF-8","google-assistant-api-version":"v1","x-forwarded-for":"XXXXX","x-forwarded-host":"XXXXX","x-forwarded-port":"3001","x-forwarded-proto":"https","x-forwarded-server":"traefik","x-real-ip":"XXXXX"}
2021-09-10T05:36:59.437219567Z HttpActions:httpActionsRegister(/smarthome): request.headers.authorization = Bearer XXXXX
2021-09-10T05:36:59.437352951Z HttpActions:httpActionsRegister(/smarthome): reqdata = {"inputs":[{"intent":"action.devices.QUERY","payload":{"devices":[{"id":"aec7a9bb.661578"},{"id":"cb782baf.ebdc98"},{"id":"e271d04234a4125a"},{"id":"4cb98146.ce54"},{"id":"79ab566d.42c538"}]}}],"requestId":"6700015578589366527"}
2021-09-10T05:36:59.438375861Z HttpActions:httpActionsRegister(/smarthome): user: XXXXX
2021-09-10T05:36:59.438769243Z HttpActions:httpActionsRegister(/smarthome): QUERY
2021-09-10T05:36:59.439799028Z HttpActions:_query()
2021-09-10T05:36:59.441220945Z Device:getStates(): deviceIds = ["aec7a9bb.661578","cb782baf.ebdc98","e271d04234a4125a","4cb98146.ce54","79ab566d.42c538"]
[... some more lines about our devices current state...]
2021-09-10T05:36:59.444506182Z Device:getStates(with-deviceIds): states[deviceId] = {"online":true,"thermostatMode":"heat","thermostatTemperatureSetpoint":20,"thermostatTemperatureAmbient":23.875}
2021-09-10T05:36:59.445664455Z HttpActions:_query(): deviceStates = [... answer with the state of my devices (current temperatures, are lights on or off ...]
2021-09-10T05:36:59.450370828Z POST /smarthome 200 13.636 ms - 515
```