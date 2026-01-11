Once the request/response scripts are written and functional, Stripper is transparent to the pentester, since all the work occurs under the hood. This allows the use of automatic tools both within Burp itself and with external tools. You can use Stripper alongside tools such as SQLMap, your favorite fuzzer, intruder, and others.

# Steps

1. Write the corresponding request/response scripts
2. 

# Playground
Here, we will take a look at the `User enumeration` section of the [playground](https://github.com/dfuribez/crypto-sripper-playground).

## Write the corresponding script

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