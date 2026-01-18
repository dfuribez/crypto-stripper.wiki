Sometimes, applications perform validations on the client side, validations than can be trivially bypassed by modifying the server response. However, there are some scenarios where the bypass can be more challenging, either because the server response is encrypted or because there is a short window of time to perform the bypass. In these tricky situations, `Stripper` can be a powerful tool

# Steps

1. Identify how the response needs to be modified.
2. Write a `Stripper` script to automatically perform the required modifications.


# Playground
Here, we will take a look at the `Client-side validation` section of the [playground](https://github.com/dfuribez/crypto-sripper-playground).

## Which part of the response needs to be modified?

```js
async function clientSide(username, password) {
  let request = await fetch("clientSide", { method: "post" });
  let code = request.status;

  let message;

  if (code != 200) {
    message = "Error, try again";
  } else {
    try {
      let response = await request.text();

      let username = CryptoJS.AES.decrypt(response, "supersecret").toString(
        CryptoJS.enc.Utf8,
      );

      if (username == "admin") {
        message = "Well done :)";
      } else {
        message = "not authorized :(";
      }
    } catch (err) {
      message = err.toString();
    }
  }
  document.getElementById("response").innerText = message;
}
```

From the code above, we can identify:

1. The response needs return status code 200.
2. The client expects the response to be the value `admin` encrypted using the key `supersecret`

## Writing the response script

```js
async function decrypt(body, headers, urlParameters, httpMethod, host, port, secure, path, statusCode, reasonPhrase, url, messageId, source) {
  console.error("only use console.error to debug")
  console.error("the use of console.log will cause the process to fail")

  // addIssue("name", "details", "remediation", "background", "remediation background")
  // setAnnotation(color.NONE, "Add your annotations here")
  eventLog = ""
  intercept = null // null: follow proxy configuration, true: force interception, false: does not intercept

  // Change the response status code
  statusCode = 200

  body = CryptoJS.AES.encrypt("admin", "supersecret").toString()
  setAnnotation(color.PINK, "Modified response")

  return [body, headers, urlParameters, httpMethod, host, port, secure, path, statusCode, reasonPhrase, eventLog, intercept]
}
```

>[!note]
> Remember, you can use `console.error()` or `print("", file=sys.stderr)`, `addIssue()` or `setAnnotation()` to debug the script using the `Stripper Preview` tab. [Read more here.](https://github.com/dfuribez/crypto-stripper/wiki/Stripper-Preview).

Now, make sure to add the endpoint to the scope

<p align="center">
<img width="786" height="276" alt="image" src="https://github.com/user-attachments/assets/3073c325-bdcd-4c2b-81fa-b89884232917" />
</p>

Next time the `Stripper` detects a response to that endpoint, the response will be automatically modified and returned to the client.