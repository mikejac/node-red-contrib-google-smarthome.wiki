This is a list of possible errors and how to fix them:

* `redirect_uri ... invalid` during login process
    * JWT Key is wrong. Create a new key as described on [Step "Enable HomeGraph API" in the Readme](https://github.com/mikejac/node-red-contrib-google-smarthome#enable-homegraph-api). Check that the correct project is selected while creating the key.
* `HttpActions:requestSync(): error; {"error":{"code":403,"message":"The caller does not have permission","status":"PERMISSION_DENIED"}}`
    * Account not linked or link became invalid. Unlink and relink your account in Google Home app.
* `Auth:isValidClient(): clientId does not match!`
    * Client ID in configuration and in Google Actions Console must be identical.
    * Some special characters can lead to problems. Use alphanumeric client ID and secret only.