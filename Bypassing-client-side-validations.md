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