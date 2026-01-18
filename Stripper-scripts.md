>[!warning]
>The extension invokes scripts using system commands and stores the request/response content inside a temporary file. Therefore, be cautious with the scripts you import into the extension.

Stripper can use up to two different scripts: one to handle requests and another to handle responses. For simplicity, both scripts use the same template. Below it is a list of the parameters passed to the `encrypt` and `decrypt` functions:

# Script parameters

| Parameter       | Usage              | Type           | Example                                                                            | Description                                                                                                                                                                               |
| --------------- | ------------------ | -------------- | ---------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `body`          | Request / Response | `String`       | *(empty)*                                                                          | Request/response body.                                                                                                                                                                    |
| `headers`       | Request / Response | `List<String>` | [<br>  `"Content-Type: application/json"`,<br>  `"Authorization: Bearer ..."`<br>] | List of headers.                                                                                                                                                                          |
| `urlParameters` | Request            | `List<Map>`    | [<br>  `{name: "foo", value: "bar"}`<br>]                                          | List of URL parameters. Only used in request scripts.<br>Response scripts will receive an empty list.                                                                                     |
| `httpMethod`    | Request / Response | String         | `GET`<br>`POST`                                                                    | Request's HTTP method                                                                                                                                                                     |
| `host`          | Request / Response | String         |                                                                                    | Request's host                                                                                                                                                                            |
| `port`          | Request / Response | int            |                                                                                    | Request's port                                                                                                                                                                            |
| `secure`        | Request / Response | boolean        |                                                                                    |                                                                                                                                                                                           |
| `path`          | Request / Response | String         |                                                                                    |                                                                                                                                                                                           |
| `statusCode`    | Response           | `Numeric`      | `500`                                                                              | Response status code. Only used in response scripts.<br>Request scripts will receive any number or `undefined`.                                                                           |
| `reasonPhrase`  | Response           | `String`       | `Internal Server Error`                                                            | Response reason phrase. Only used in response scripts.<br>Request scripts will receive an empty string or `undefined`.                                                                    |
| `url`           | Request / Response | `String`       | `https://victim-site.com`                                                          | The URL of the request.                                                                                                                                                                   |
| `messageId`     | Request / Response | `Numeric`      | `0`                                                                                | Links a response to its originating request.<br><br>For calls made directly from the **Stripper preview** or via the context menu **Decrypt**, this value will be `-1`.                   |
| `source`        | Request / Response | String         | `proxy`<br>`intruder`<br>`repeater`                                                | The tool from which the request/response was issued. [Tools](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/core/ToolType.html#enum-constant-summary) |


# `decrypt` function
This function is called whenever the data needs to be displayed in plain text to the pentester. Either inside the proxy (once the endpoint is added to the extension's scope) or when the `decrypt` menu is used)

# `encrypt` function
>[!important]
>This function is only implemented in request scripts

This function is called before the request is sent to the server, as the plain-text request modified by the pentester needs to be re-encrypted for the server to process it correctly.

Remember that `Stripper` can be used for more than just encryption bypass.  
You can use this function to perform any action that needs to be done **before** the request is sent to the server, and that can be **transparent** to the pentester.  

For example, tasks like refreshing a token, modifying headers, or injecting session data can all be handled here.

# Functions
Two functions can be called inside the scripts:

`addIssue("name", "details", "remediation", "background", "remediation background")`
`setAnnotation(color.NONE, "Add your annotations here")`


# Return values
The expected parameters that must be returned are, in this order: `body`, `headers`, `urlParameters`, `httpMethod`, `host`, `port`, `secure`, `path`, `statusCode`, `reasonPhrase`, `eventLog`, `intercept`

With the exception of `eventLog` and `intercept`, all returned parameters represent a portion of the original request/response. Any modification to these values will be reflected in the resulting request/response.

The `eventLog` value is used to display a message in Burp’s event log window useful for debugging purposes.

`intercept` specifies whether the extension should intercept the endpoint (`true`), not intercept it (`false`), or follow the current proxy interception rules (`null`).

>[!important]
>These values are used to generate the new request/response, so be careful with what you modify. For example, modifying the returned host parameter will cause the new request to be sent to that host instead of the original.