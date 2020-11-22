This is an **incomplete** list of possible errors and ideas on how to fix them:

**redirect_uri ... invalid**
- JWT Key is wrong. Create a new key as described on [Step "Enable HomeGraph API" in the Readme](https://github.com/mikejac/node-red-contrib-google-smarthome#enable-homegraph-api). Check that the correct project is selected while creating the key.

<br>

**HttpActions:requestSync(): error; {"error":{"code":403,"message":"The caller does not have permission","status":"PERMISSION_DENIED"}}`**
- Account not linked or link became invalid. Unlink and relink your account in Google Home app.

<br>

**clientId does not match!**
- Client ID defined in config and in Google Actions Console do not match.

<br>

**Error on loading auth storage: Error: EACCES: permission denied, open '...'**
- Auth storage file (`google-smarthome-auth-*.json in Node-Red's userDir) has invalid file permissions. The file must be readable and writable by the user as which Node-Red is running.
