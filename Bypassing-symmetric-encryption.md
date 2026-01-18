# How symmetric encryption works?
In symmetric encryption, the client and server share a single key that is used to encrypt and decrypt requests and responses.
This presents a weakness: since we always have access to the client, we can (some times with some effort) obtain the key.

# Implementations
There are a few ways symmetric encryption can be implemented:
1. Static key: the key is hardcoded and remains the same for every request.
2. A new encryption key is generated for each session or request. To allow the server to decrypt the incoming request, this key must be sent along with the request (through a custom HTTP header or embedded within the payload).

Since the first scenario is trivial, we will focus on the second one. There are two possible approaches:

1. *Force the client to use a static key*: For web applications, this can be done using Burp Suite's match and replace feature or the browsers script's override. For mobile  applications, the app must be recompiled with the new key, or a tool like Frida can be used.
2. *Work with the request as is*: Intercept the generated key and decrypt/encrypt on the fly.  

# Steps
1. Locate the key.
2. Write a Stripper script.

>[!note]
>In this example we won't be forcing a static key.

# Playground
We will be focusing on the `Random KEY` section of the <a href="https://github.com/dfuribez/crypto-sripper-playground" target="_blank">playground</a>

## Locating the key

By inspecting the client’s code, we can identify the function responsible for the encryption:

```js
async function randomKey(username, password) {
  var key = CryptoJS.lib.WordArray.random(32).toString()
  var encUser = CryptoJS.AES.encrypt(username, key).toString()
  var encPass = CryptoJS.AES.encrypt(password, key).toString()

  let request = await fetch("random", {
    method: "post",
    headers: {
      "x-key": key,
      "content-type": "application/json"
    },
    body: JSON.stringify({
      username: encUser,
      password: encPass,
      source: "2"
    })
  })

  let response = await request.text();

  let decrypted_response = CryptoJS.AES.decrypt(
    response, key).toString(CryptoJS.enc.Utf8)

  document.getElementById("response").innerText = decrypted_response
}
```

Here, we can observe that:
1. A random key is generated before each request.
2. `password` and `username` are encrypted using this key.
3. The `x-key` header is used to send the key to the server.
4. The Server's response is encrypted using the same key.

This can be confirmed by examining the request. 

<p align="center">
<img src="https://github.com/user-attachments/assets/a34fc5f0-a375-472d-bba6-daeb1ce6f71a">
<div align="center">Encrypted request/response</div>
</p>


## Writing the request script
First we will implement the `decrypt` function. Remember, the result of this function is what you'll see as "plain text" inside the proxy and repeater.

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

  // Retrieves the key
  let xKeyHeader = headers.find(h => h.toLowerCase().startsWith("x-key:"))
  console.error(xKeyHeader)
  let key = xKeyHeader.split(": ")[1]
  console.error(key);
  let jsonBody = JSON.parse(body)
  
  // Decrypt the parameters with the key
  jsonBody.username = CryptoJS.AES.decrypt(
    jsonBody.username, key).toString(CryptoJS.enc.Utf8)
  jsonBody.password = CryptoJS.AES.decrypt(
    jsonBody.password, key).toString(CryptoJS.enc.Utf8)

  // Stringify the new body
  body = JSON.stringify(jsonBody)
  console.error(messageId)

  return [body, headers, urlParameters, httpMethod, host, port, secure, path, statusCode, reasonPhrase, eventLog, intercept]
}
```
>[!note]
> Remember, you can use `console.error()` or `print("", file=sys.stderr)`, `addIssue()` or `setAnnotation()` to debug the script using the `Stripper Preview` tab. [Read more here.](https://github.com/dfuribez/crypto-stripper/wiki/Stripper-Preview).


Finally, let's write the `encrypt` function. This function will re-encrypt the modified request before it is sent to the server.

```js
async function encrypt(body, headers, urlParameters, httpMethod, host, port, secure, path, statusCode, reasonPhrase, url, messageId, source) {
  console.error("only use console.error to debug")
  console.error("the use of console.log will cause the process to fail")

  // addIssue("name", "details", "remediation", "background", "remediation background")
  // setAnnotation(color.GREEN, "Add your annotations here")
  eventLog = ""

  // Retrieve the key
  let xKeyHeader = headers.find(h => h.toLowerCase().startsWith("x-key:"))
  let key = xKeyHeader.split(": ")[1]

  let jsonBody = JSON.parse(body)
  
  // Encrypt with the same key
  jsonBody.username = CryptoJS.AES.encrypt(
    jsonBody.username, key).toString()
  jsonBody.password = CryptoJS.AES.encrypt(
    jsonBody.password, key).toString()
  
  // Save the key for later use in the response script
  saveKey(key, messageId)
  // Stringify the new body
  body = JSON.stringify(jsonBody)
    console.error(messageId)

  setAnnotation(color.GREEN, "Decrypted request")

  return [body, headers, urlParameters, httpMethod, host, port, secure, path, statusCode, reasonPhrase, eventLog];
}
```

>[!important]
>In `Stripper`, response and request scripts are independent, so the reponse script cannot access the request headers to retrieve the key.<br> This is where the `messageId` becomes useful, as it is a numeric value that links a request to its corresponding response.


To store the key, we will save a JSON object to a file where the `messageId` is the key and the value is the corresponding encryption key.

```js
function saveKey(key, messageId) {
  let keys = JSON.parse(fs.readFileSync("keys"))
  keys[messageId] = key
  fs.writeFileSync("keys", JSON.stringify(keys))
}
```

## Writing the response script
Now that we have everything we need, let's write the response script. The only function we will implement is `decrypt`.

First, let's write a function to read the key from the JSON file

```js
function readKey(messageId) {
  let keys = JSON.parse(fs.readFileSync("keys"))
  return keys[messageId] 
}
```

Next, implement the `decrypt` function:

>[!important]
>Since the client expects the server response to be encrypted, use the `source` parameter to check if the source tool is the proxy; if so, return the original unencrypted response.

```js
// Crypto Stripper
// Examples: https://github.com/dfuribez/crypto-stripper/wiki#examples

let fs = require("fs");
let CryptoJS = require("crypto-js")
async function decrypt(body, headers, urlParameters, httpMethod, host, port, secure, path, statusCode, reasonPhrase, url, messageId, source) {
  eventLog = ""

  // If the request is issued by the proxy
  // return the original encrypted response
  if (source == "proxy") {
    return [body, headers, urlParameters, httpMethod, host, port, secure, path, statusCode, reasonPhrase, eventLog]
  }

  // Read the key
  let key = readKey(messageId)
  console.error(key)
  console.error(messageId)

  // Decrypt the body
  body = CryptoJS.AES.decrypt(body, key).toString(CryptoJS.enc.Utf8)
  return [body, headers, urlParameters, httpMethod, host, port, secure, path, statusCode, reasonPhrase, eventLog]
}

(...)
```
Now, make sure to add the endpoint to the scope

<p align="center">
<img width="786" height="276" alt="image" src="https://github.com/user-attachments/assets/3073c325-bdcd-4c2b-81fa-b89884232917" />
</p>

After adding the endpoint to the scope, the `decrypt()` function will be called. Then, you will see the request in plain text. If you send the request, you will see the decrypted response.

<p align="center">
<img src = "https://github.com/user-attachments/assets/feae8fb2-fcd7-4bf3-b19e-e8b3905b4be5">
<div align="center">Decrypted request/response</div>
</p>