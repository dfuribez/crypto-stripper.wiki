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

### Locating the public key
In this case, by inspecting the application, we can observe a request to `/handshake`. In the response we can find the public key

<p align="center">
<img src="https://github.com/user-attachments/assets/d3efc3d2-1d44-45de-95ba-5366a990792b">
<div align="center"><i>/handshake</i> response</div>
</p>

### Genereting new keys
Now that we know where the public key (our target) is, the next step is to generate a new public/private key pair.

But first, we need to know the original key size. We will use openssl, save the key as key.pem, and then run the following command:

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

Now that we know the key size is 2048 bits, we can proceed to generate the keys. We will use the following `openssl` commands that will generate two files `privatekey.pem` and `publickey.pub`

```sh
openssl genrsa -out privatekey.pem <length>
openssl rsa -in privatekey.pem -out publickey.pub -pubout
```

### Forcing the client to use our key
We will implement a response script, in Stripper's main tab, generate a new template (we will be using Java Script). Since this is a response script, the logic needs to be implemented inside the `decrypt` function

```js
// Crypto Stripper
// Examples: https://github.com/dfuribez/crypto-stripper/wiki#examples

let fs = require("fs");

let GENERATED_PUBLIC_KEY = `<generated public key here>`

// Function that performs the decryption
function decrypt(body, headers, params, statusCode, reasonPhrase, url, messageId) {
    let replaceResponse = false;  // only used in responses
    // make sure we only modify the response for /handshake
    if (url.includes("/handshake")) {
        replaceResponse = true
        let jsonBody = JSON.parse(body)
        let originalKey = jsonBody.publicKey

        // Store the original public key for later use
        fs.writeFileSync("originalKey", originalKey)

        // Replace the public key
        jsonBody.publicKey = GENERATED_PUBLIC_KEY

        // Stringify the new body
        body = JSON.stringify(jsonBody)
    }
    
    return [body, headers, params, statusCode, reasonPhrase, replaceResponse]
}

(...)
```

>[!important]
> Make sure `repaceResponse` is set to `true`; otherwise, Stripper will only modify the response inside the Repeater while the client will still receive the original response, causing the bypass to fail.

### Writing the request script
#### Decrypt function
Here, the decryption is done using the ***generated private key***

```js
// Crypto Stripper
// Examples: https://github.com/dfuribez/crypto-stripper/wiki#examples

let fs = require("fs");
let crypto = require("crypto");

let GENERATED_PRIVATE_KEY = `<generated private key>`

// Function that performs the decryption
function decrypt(body, headers, params, statusCode, reasonPhrase, url, messageId) {
    let replaceResponse = false;  // only used in responses
    // if the endpoint is /handshake return the request as is
    if (url.includes("/handshake")) {
        return [body, headers, params, statusCode, reasonPhrase, replaceResponse]
    }

    let jsonBody = JSON.parse(body)
    let rsaConfig = {
        key: GENERATED_PRIVATE_KEY,  // use the generated private key
        padding: crypto.constants.RSA_PKCS1_PADDING
    }
    // Decrypt the parameters
    let username = crypto.privateDecrypt(rsaConfig,
        Buffer.from(jsonBody.username, "base64")
    ).toString()

    let password = crypto.privateDecrypt(rsaConfig,
        Buffer.from(jsonBody.password, "base64")
    ).toString()

    console.error("dec: " + username)

    // Generate and stringify the new body
    jsonBody.password = password
    jsonBody.username = username

    body = JSON.stringify(jsonBody)

    return [body, headers, params, statusCode, reasonPhrase, replaceResponse]
}

(...)
```

>[!note]
> Remember, you can use `console.error()` or `print("", file=sys.stderr)` to debug the script using the `Stripper Preview` tab. [Read more here.](https://github.com/dfuribez/crypto-stripper/wiki/Stripper-Preview).

#### Encrypt function

```js
(...)
// Function that perform encryption
function encrypt(body, headers, params, statusCode, reasonPhrase, url, messageId) {
    // if the endpoint is /handshake return the request as is
    if (url.includes("/handshake")) {
        return [body, headers, params, statusCode, reasonPhrase]
    }

    // Read the original public key
    let originalKey = fs.readFileSync("originalKey")

    let jsonBody = JSON.parse(body)

    // Encrypt using the original public key
    let rsaConfig = {
        key: originalKey,
        padding: crypto.constants.RSA_PKCS1_PADDING
    }

    let username = crypto.publicEncrypt(rsaConfig,
        Buffer.from(jsonBody.username)
    ).toString("base64");

    let password = crypto.publicEncrypt(rsaConfig,
        Buffer.from(jsonBody.password)
    ).toString("base64");

    console.error(jsonBody.username)
    console.error(username)

    jsonBody.username = username
    jsonBody.password = password
    
    body = JSON.stringify(jsonBody)

    return [body, headers, params, statusCode, reasonPhrase];
}
(...)
```

Now we can intercept the request in plain text

<p align="center">
<img src="https://github.com/user-attachments/assets/6ef27534-2db9-4cdd-94b1-22e811618ff9">
<div align="center">Request in plain text</div>
</p>
