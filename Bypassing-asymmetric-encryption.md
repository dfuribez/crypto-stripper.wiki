# How does asymmetric encryption works?
In asymmetric encryption, two keys are used: one public and one private.
The public key is used to encrypt the message, while the private key is used to decrypt it.

As its name implies, the public key needs to be shared and this is what we will leverage for the bypass

# How to bypass asymmetric encryption

There are two common situations:
1. The public key is stored in the client-side application (web or mobile)
2. The application makes a request to retrieve the current public key from the server

> [!NOTE]  
> Here we will only explore the scenario where the public key is shared via a request to the server.
> If the key is hard-coded in the client the replacement can be done using Burp's match and replace feature or the browser's script override feature
> For mobile applications, the app must be recompiled with the new key, or the key can be replaced using a tool like Frida.

## Steps

1. Locate the public key.
2. Generate your own key pair.
3. Force the client to use the public key generated in the previous step.
4. Write a Stripper script to:
   - Decrypt the request sent by the client using your private key
   - Encrypt the request with the original public key before it is sent to the server
5. Have fun

# Playground
Here, we will take a look at the `Signature` section of the [playground](https://github.com/dfuribez/crypto-sripper-playground).

# Locating the public key
By inspecting the application, we can observe a request to `/handshake` whose response includes the public key.

<p align="center">
<img src="https://github.com/user-attachments/assets/d3efc3d2-1d44-45de-95ba-5366a990792b">
<div align="center"><i>/handshake</i> response</div>
</p>

# Genereting new keys
Now that we know where the public key (our target) is, the next step is to generate a new public/private key pair.

But first, we need to know the original key size. We will use openssl. Save the key as key.pem, and then run the following command:

```sh{2}
> openssl rsa -noout -text -pubin -in key
Public-Key: (2048 bit)
Modulus:
    00:8d:d3:8e:6c:ce:d2:65:b7:c6:a7:09:fe:c0:bd:
    13:79:bd:79:02:f3:44:ae:8e:02:c3:95:63:22:bf:
    16:7a:98:f4:67:fd:a1:70:dc:82:d7:5f:0e:61:e1:
    a2:8a:b6:6f:66:c6:61:d5:44:ae:68:70:38:4b:02:
    54:67:e4:6b:67:0e:24:31:b3:e4:06:57:bb:7e:87:
    87:6c:9e:cb:c0:a1:c2:37:35:ea:1b:a9:16:15:8b:
    bd:52:a5:f7:c2:db:17:6d:2b:a2:6d:6c:c7:e2:22:
    1f:a8:49:ca:fb:f5:14:75:dd:4d:d0:1b:d0:18:9a:
    f8:7d:da:ea:0c:00:30:56:c3:47:b6:3b:d9:f8:11:
    83:74:87:0c:7b:bc:fc:07:38:14:8d:11:4d:2b:23:
    31:b9:6f:84:5a:0d:5e:e4:06:fa:b8:a1:41:2a:fd:
    0e:bf:3c:af:cf:76:b4:cd:47:06:10:e9:80:5f:0a:
    7f:9a:a4:5c:a3:9a:ec:b4:08:1e:be:f6:da:32:a9:
    2b:fd:ca:94:69:62:73:85:da:52:6d:15:fa:f0:42:
    1e:89:3c:89:c4:e0:99:2b:06:b4:18:8c:4b:15:d2:
    e6:8f:85:bb:73:47:cd:c3:25:cd:a3:36:28:40:37:
    ca:56:6b:89:5d:24:d8:d5:b5:3a:92:6f:9b:99:27:
    3b:4b
Exponent: 65537 (0x10001)
```

Given a key size of 2048 bits, we will use the following `openssl` commands to generate the private and public keys: `privatekey.pem` and `publickey.pub`.

```sh
openssl genrsa -out privatekey.pem 2048
openssl rsa -in privatekey.pem -out publickey.pub -pubout
```

# Forcing the client to use our key

## Writing the response script
We will implement a response script, in Stripper's main tab, generate a new template (we will be using Java Script). Since this is a response script, the logic needs to be implemented inside the `decrypt` function

```js
async function decrypt(body, headers, urlParameters, httpMethod, host, port, secure, path, statusCode, reasonPhrase, url, messageId, source) {
  console.error("only use console.error to debug")
  console.error("the use of console.log will cause the process to fail")

  // addIssue("name", "details", "remediation", "background", "remediation background")
  // setAnnotation(color.NONE, "Add your annotations here")
  eventLog = ""
  intercept = null // null: follow proxy configuration, true: force interception, false: does not intercept


  // If the endpoint is /handshake
  if (url.includes("https://crypto-stripper-playground.local:3000/handshake")) {
    var jsonBody = JSON.parse(body)
    // Save the original key
    fs.writeFileSync("originalKey", jsonBody.publicKey)
    // Replace the key with the generated
    body = JSON.stringify({publicKey: GENERATED_PUBLIC_KEY})
    setAnnotation(color.ORANGE, "Replaced key")
  }

  return [body, headers, urlParameters, httpMethod, host, port, secure, path, statusCode, reasonPhrase, eventLog, intercept]
}
```

>[!note]
> Remember, you can use `console.error()` or `print("", file=sys.stderr)`, `addIssue()` or `setAnnotation()` to debug the script using the `Stripper Preview` tab. [Read more here.](https://github.com/dfuribez/crypto-stripper/wiki/Stripper-Preview).
>The function 

Now, add the endpoint to the scope

<p align="center">
<img width="814" height="568" alt="Screenshot From 2027-01-10 21-53-28" src="https://github.com/user-attachments/assets/b7550e0e-e1bf-4260-a7e6-df34ddd2c5f8" />
</p>


From this point on, every request the client makes to `/handshake` returns the **generated public key**. As a result, any data encrypted with this key can be decrypted using the corresponding private key. We store the original public key so that we can encrypt the request again before forwarding it to the server.


## Writing the request script

### Decrypt function
Here, the decryption is done using the ***generated private key***

```js
async function decrypt(body, headers, urlParameters, httpMethod, host, port, secure, path, statusCode, reasonPhrase, url, messageId, source) {
  console.error("only use console.error to debug")
  console.error("the use of console.log will cause the process to fail")

  // addIssue("name", "details", "remediation", "background", "remediation background")
  // setAnnotation(color.NONE, "Add your annotations here")
  eventLog = ""
  intercept = null // null: follow proxy configuration, true: force interception, false: does not intercept

  // If the endpoint is /handshake return the original request
  if (url.includes("https://crypto-stripper-playground.local:3000/handshake")) {
    setAnnotation(color.RED, "asda")
    return [body, headers, urlParameters, httpMethod, host, port, secure, path, statusCode, reasonPhrase, eventLog, intercept]
  }
  var jsonBody = JSON.parse(body);

  // Decrypt using the generated private key
  let password = Buffer.from(jsonBody.password, "base64");
  let username = Buffer.from(jsonBody.username, "base64");

  let decParams = {
    key: GENERATED_PRIVATE_KEY,  // Generated private key
    padding: crypto.constants.RSA_PKCS1_OAEP_PADDING,
    oaepHash: "sha256",
  };

  let decPassword = crypto.privateDecrypt(decParams, password).toString();
  let decUsername = crypto.privateDecrypt(decParams, username).toString();

  // Generate the new body with the decrypted data
  body = JSON.stringify({ username: decUsername, password: decPassword });

  return [body, headers, urlParameters, httpMethod, host, port, secure, path, statusCode, reasonPhrase, eventLog, intercept]
}
```

### Encrypt function

```js
async function encrypt(body, headers, urlParameters, httpMethod, host, port, secure, path, statusCode, reasonPhrase, url, messageId, source) {
  console.error("only use console.error to debug")
  console.error("the use of console.log will cause the process to fail")

  // addIssue("name", "details", "remediation", "background", "remediation background")
  //setAnnotation(color.GREEN, "Add your annotations here")
  eventLog = ""

  // If the endpoint is /handshake return the original request
  if (url.includes("https://crypto-stripper-playground.local:3000/handshake")) {
    return [body, headers, urlParameters, httpMethod, host, port, secure, path, statusCode, reasonPhrase, eventLog, intercept]
  }

  var jsonBody = JSON.parse(body)

  var username = Buffer.from(jsonBody.username)
  var password = Buffer.from(jsonBody.password)

  // Read the original key
  var originalPublicKey = fs.readFileSync("originalKey").toString()

  // Encrypt using the original public key
  var encParams = {
    key: originalPublicKey,  // original public key
    padding: crypto.constants.RSA_PKCS1_OAEP_PADDING,
    oaepHash: "sha256",
  };

  var username = crypto.publicEncrypt(encParams, username).toString("base64")
  var password = crypto.publicEncrypt(encParams, password).toString("base64")

  console.error(username)

  // Generate the new body
  body = JSON.stringify({username: username, password: password})

  return [body, headers, urlParameters, httpMethod, host, port, secure, path, statusCode, reasonPhrase, eventLog];
}
```

Now we can intercept the request in plain text

<p align="center">
<img src="https://github.com/user-attachments/assets/6ef27534-2db9-4cdd-94b1-22e811618ff9">
<div align="center">Request in plain text</div>
</p>
