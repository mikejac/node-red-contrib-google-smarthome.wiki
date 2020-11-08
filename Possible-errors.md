This is an **incomplete** list of possible errors and ideas on how to fix them:

* `redirect_uri ... invalid` during login process
    * JWT Key is wrong. Create a new key as described on [Step "Enable HomeGraph API" in the Readme](https://github.com/mikejac/node-red-contrib-google-smarthome#enable-homegraph-api). Check that the correct project is selected while creating the key.
* `HttpActions:requestSync(): error; {"error":{"code":403,"message":"The caller does not have permission","status":"PERMISSION_DENIED"}}`
    * Account not linked or link became invalid. Unlink and relink your account in Google Home app.
* `clientId does not match!` in log during login process
    * Client ID defined in config and in Google Actions Console do not match.
    * Client ID or client key contains special characters (spaces, plus signs etc.) that can't get correctly decoded by the service. Use alphanumeric ID and key only (upper and lower case, numbers).
* `Auth:loadAuth(): err: Error: ENOENT: no such file or directory, open '/data/google-somefilename.json'`
    * Auth storage can't be read or written. Check file permissions and owner.
