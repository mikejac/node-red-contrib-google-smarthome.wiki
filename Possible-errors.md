This is an **incomplete** list of possible errors and ideas on how to fix them:

<br>

**redirect_uri ... invalid**
- JWT Key is wrong. Create a new key as described on [Step "Enable HomeGraph API" in the Readme](https://github.com/mikejac/node-red-contrib-google-smarthome#enable-homegraph-api). Check that the correct project is selected while creating the key.

<br>

**HttpActions:requestSync(): error; {"error":{"code":403,"message":"The caller does not have permission","status":"PERMISSION_DENIED"}}`**
- Wait. Sometimes this error fixes itself after a few minutes.
- If waiting does not help, unlink and relink your account in Google Home app.

<br>

**clientId does not match!**
- Client ID defined in config and in Google Actions Console do not match.
- Client ID and secret with special characters (spaces, plus signs, etc.) can lead to problems. Try with alphanumeric (a-z, A-Z, 0-9) ID an secret.

<br>

**Error on loading auth storage: Error: EACCES: permission denied, open '...'**
- Auth storage file (`google-smarthome-auth-*.json in Node-Red's userDir) has invalid file permissions. The file must be readable and writable by the user as which Node-Red is running.

<br>

**"INVALID_ARGUMENT" or "Request contains an invalid argument"**
- Happens when this module reports an invalid state value to Google. For example an out-of-range value (window opened to 120% where only 0-100% allowed) or an invalid field name.
- Usually not your fault. Please create an issue on GitHub. Include the error message from Node-Red's debug panel, either as JSON or as screenshot with all branches expanded (so that we see the complete "data" object included in the message).

<br>

**HttpActions:requestSync(): error; {"error":{"code":403,"message":"The caller does not have permission","status":"PERMISSION_DENIED"}}**
- Reasons for this error are currently unknown [Help wanted].

<br>

**Login page in the Google Home app is empty**
- Check if the URLs in Google Actions Console are correct. Auth URL is https://example.com:3001/oauth, Token URL is https://example.com:3001/token, Fullfillment URL is https://example.com:3001/smarthome (if path setting in config is empty). Especially check for http**s**:// protocol and correct port. There must not be any additional slashes in the middle or at the end of the URLs.

<br>

**Error "Missing SmartHome" on a device node in Node-Red's editor**
- On the device node you selected a configuration which does not have an associated management node. Create a management node with this configuration.