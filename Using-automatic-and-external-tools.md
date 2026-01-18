Once the request/response scripts are written and functional, Stripper is transparent to the pentester, since all the work occurs under the hood. This allows the use of automatic tools both within Burp itself and with external tools. You can use Stripper alongside tools such as SQLMap, your favorite fuzzer, intruder, and others.

# Steps

1. Write the corresponding request and response scripts.
2. Integrate the extension with external tools as needed.

# Playground
Here, we will take a look at the `User enumeration` section of the [playground](https://github.com/dfuribez/crypto-sripper-playground).

## Write the corresponding script

First, let’s take a look at the application’s source code:

```js
async function enumeration(username, password) {
  let encUsername = encodeURIComponent(
    CryptoJS.AES.encrypt(username, "secret").toString(),
  );

  let request = await fetch(`/path/${encUsername}/login`);
  let response = await request.json();

  document.getElementById("response").innerText = response.message;
}
```

We can identify that:

1. The username is encrypted using the key `secret`.
2. The username is transmitted as part of the URL path.

## Before writing the script

Since the username is included in the URL path, adding the URL to the scope via the contextual menu will only add the current URL with the current username. When the username changes, the extension will not recognize the new URL. To address this, the extension supports defining paths using regular expressions.

The endpoint we want to add is `https://crypto-stripper-playground.local:3000/path/.*/login`

To define a URL using a regular expression, go to the Crypto Stripper main tab, paste it in the `Scope` section, and add it to the scope.

<p align="center">
<img alt="Screenshot From 2026-01-10 21-53-28" src="https://github.com/user-attachments/assets/64187503-5804-4984-8e09-01db9179824a" />
</p>

The extension is now able to identify the path regardless of changes to the username.


## Writing the request script

### Decrypt function

```js
async function decrypt(body, headers, urlParameters, httpMethod, host, port, secure, path, statusCode, reasonPhrase, url, messageId, source) {
  console.error("only use console.error to debug")
  console.error("the use of console.log will cause the process to fail")

  // addIssue("name", "details", "remediation", "background", "remediation background")
  // setAnnotation(color.NONE, "Add your annotations here")
  eventLog = ""
  intercept = null // null: follow proxy configuration, true: force interception, false: does not intercept

  // Get the username form the URL
  var usernamePath = path.match(/path\/(.*?)\/login/)[1]
  // URL decode
  var decodedUsername = decodeURIComponent(usernamePath, "base64")
  var username = CryptoJS.AES.decrypt(decodedUsername, "secret").toString(CryptoJS.enc.Utf8)

  setAnnotation(color.RED, "Decrypted request")

  // set the new path with the decrypted username
  path = "/path/" + username +  "/login"

  return [body, headers, urlParameters, httpMethod, host, port, secure, path, statusCode, reasonPhrase, eventLog, intercept]
}
```

>[!note]
> Remember, you can use `console.error()` or `print("", file=sys.stderr)`, `addIssue()` or `setAnnotation()` to debug the script using the `Stripper Preview` tab. [Read more here.](https://github.com/dfuribez/crypto-stripper/wiki/Stripper-Preview).

### Encrypt function

```js
async function encrypt(body, headers, urlParameters, httpMethod, host, port, secure, path, statusCode, reasonPhrase, url, messageId, source) {
  console.error("only use console.error to debug")
  console.error("the use of console.log will cause the process to fail")

  // addIssue("name", "details", "remediation", "background", "remediation background")
  // setAnnotation(color.GREEN, "Add your annotations here")
  eventLog = ""

  // Get the username from the path
  var usernamePath = path.match(/path\/(.*?)\/login/)[1]
  // Encrypt the username
  var username = encodeURIComponent(CryptoJS.AES.encrypt(usernamePath, "secret").toString())

  // Set the new path
  path = "/path/" + username +  "/login"
  setAnnotation(color.RED, "Re-encrypted request")


  return [body, headers, urlParameters, httpMethod, host, port, secure, path, statusCode, reasonPhrase, eventLog];
}
```

Now that we have a functioning script and the path is within scope, when an encrypted request reaches Burp it is automatically decrypted, allowing it to be viewed in plain text and modified by the pentester, and then re‑encrypted before being sent to the server.

 This allows us to leverage tools such as **Intruder** by sending the decrypted request directly for further testing.

<p align="center">
<img alt="Screenshot From 2026-01-10 22-06-39" src="https://github.com/user-attachments/assets/44eb2912-8a11-441b-ae97-b436c3eb54f7" />
</p>


You can interact with it just like any other normal request; Stripper will be working under the hood.

<p align="center">
<img alt="Screenshot From 2026-01-10 21-27-46" src="https://github.com/user-attachments/assets/b406ad3a-ed8c-4cc8-8d80-1c00ba803d69" />
</p>

### Integrating external tools
But what if we want to use tools like SQLMap or ffuf?

In this case, since the request comes from another source, there is initially no way for the extension to determine whether the request is coming from the original source—which is encrypted—or from an external tool that sends payloads in plain text.

#### The workaround

1. Send a value within the request that identifies it as coming from the external tool, such as an additional HTTP header.
2. Modify the decrypt function so that, if it detects this value, it does nothing to the request, since it is already in plain text.
3. Have fun.

>[!important]
> To avoid unexpected behavior, always perform header string comparisons in lowercase.

```js
async function decrypt(body, headers, urlParameters, httpMethod, host, port, secure, path, statusCode, reasonPhrase, url, messageId, source) {
  console.error("only use console.error to debug")
  console.error("the use of console.log will cause the process to fail")

  // addIssue("name", "details", "remediation", "background", "remediation background")
  // setAnnotation(color.NONE, "Add your annotations here")
  eventLog = ""
  intercept = null // null: follow proxy configuration, true: force interception, false: does not intercept

  let xKeyHeader = headers.find(h => h.toLowerCase().startsWith("x-key:"))

  if (xKeyHeader) {
    setAnnotation(color.MAGENTA, "External tool")
    return [body, headers, urlParameters, httpMethod, host, port, secure, path, statusCode, reasonPhrase, eventLog, intercept]
  }

  // Get the username form the URL
  var usernamePath = path.match(/path\/(.*?)\/login/)[1]
  // URL decode
  var decodedUsername = decodeURIComponent(usernamePath, "base64")
  var username = CryptoJS.AES.decrypt(decodedUsername, "secret").toString(CryptoJS.enc.Utf8)

  setAnnotation(color.RED, "Decrypted request")

  // set the new path with the decrypted username
  path = "/path/" + username +  "/login"

  return [body, headers, urlParameters, httpMethod, host, port, secure, path, statusCode, reasonPhrase, eventLog, intercept]
}
```

Now, use your preferred tool, proxy the traffic through Burp, and add a custom unique header, in this case `x-key`.

`./ffuf -w common_usernames -u https://crypto-stripper-playground.local:3000/path/FUZZ/login -x http://127.0.0.1:8080 -H "x-key: crypto"`

<p align="center">
<img alt="Screenshot From 2026-01-10 22-16-35" src="https://github.com/user-attachments/assets/274c6ac5-1d2b-4b96-9830-c75b859913fa" />
</p>

