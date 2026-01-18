Sometimes developers try to ensure that a request hasn’t been tampered with by signing it. However, as with encryption, because this process occurs on the client side, it can be bypassed.

# Steps
1. Determine how the application is signing the requests.
2. Write a `Stripper` script to generate a new signature every time the request is modified

# Playground
Here, we will take a look at the `Signature` section of the [playground](https://github.com/dfuribez/crypto-sripper-playground).

## How the application is signing the request

By inspecting the client’s code, we can identify the function responsible for signing the request.

```js
async function signature(username, password) {
  let key = "S3cr37";
  let random = CryptoJS.lib.WordArray.random(10).toString()
  let body = JSON.stringify({
    username: username,
    password: password,
    source: "2"
  });

  let toBeSigned = random + key + body;

  let signature = CryptoJS.SHA256(toBeSigned).toString();

  let request = await fetch("signed", {
    method: "post",
    headers: {
      "x-key": random,
      "content-type": "application/json",
      "x-signature": signature
    },
    body: body
  })

  if (request.status == 200) {
    message = await request.text()
  } else {
    message = "server error"
  }

  document.getElementById("response").innerText = message
}
```

In the code above, we can identify:

1. The algorithm used for signing the data is `sha256`.
2. The signature consist of three parts.
   - A random string that is sent to the server in the `x-key`header.
   - A constant string: `S3cr37`
   - The stringified body
3. The signature is sent to the server in the `x-signature` header

We can verify this by modifying the request and observing the server's response. If we change either the body or the value of the `x-key` header, the server responds with a 500 error. However, if we modify any other part of the request, we don't get the error.

## Writing the script

Remember: the `encrypt` function modifies the request before it's sent to the server, while the `decrypt` function modifies how the request is displayed to the pentester. Since the request is already in plain text, we will leave the `decrypt` function unchanged.

## The `encrypt` function


>[!important]
> To avoid unexpected behavior, always perform header string comparisons in lowercase.

```js
async function encrypt(body, headers, urlParameters, httpMethod, host, port, secure, path, statusCode, reasonPhrase, url, messageId, source) {
  console.error("only use console.error to debug")
  console.error("the use of console.log will cause the process to fail")

  // addIssue("name", "details", "remediation", "background", "remediation background")
  // setAnnotation(color.GREEN, "Add your annotations here")
  eventLog = ""

  // Get the random value
  let header = headers.filter(h => h.toLowerCase().startsWith("x-key:"))
  let xkeyValue = header[0].split(": ")[1]
  console.error("Random: " + xkeyValue)

  // Remove the header x-signature
  let signatureHeader = headers.find(h => h.toLowerCase().startsWith("x-signature:"))
  headers.splice(headers.indexOf(signatureHeader), 1)

  // Prepare the data to sign
  let toSign = xkeyValue + "S3cr37" + body

  console.error(toSign)

  // Calculate the new signature
  let newSignature = crypto.createHash("sha256").update(toSign).digest("hex")

  console.error("new signature: " + newSignature)

  // Set the header with the new signature
  headers.push("x-signature:" + newSignature)
  setAnnotation(color.MAGENTA, "New calculated signature")

  return [body, headers, urlParameters, httpMethod, host, port, secure, path, statusCode, reasonPhrase, eventLog];
}
```

>[!note]
> Remember, you can use `console.error()` or `print("", file=sys.stderr)`, `addIssue()` or `setAnnotation()` to debug the script using the `Stripper Preview` tab. [Read more here.](https://github.com/dfuribez/crypto-stripper/wiki/Stripper-Preview).

Now, make sure to add the endpoint to the scope

<p align="center">
<img width="786" height="276" alt="image" src="https://github.com/user-attachments/assets/3073c325-bdcd-4c2b-81fa-b89884232917" />
</p>

Now, you can modify the request, and each time you send it to the server, the new signature is calculated.
