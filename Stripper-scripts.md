>[!warning]
>The extension invokes scripts using system commands and stores the request/response content inside a temporary file. Therefore, be cautious with the scripts you import into the extension.

Stripper can use up to two different scripts: one to handle requests and another to handle responses. For simplicity, both scripts use the same template. Below it is a list of the parameters passed to the `encrypt` and `decrypt` functions:

# Script parameters
| Parameter    | Usage               | Type           | Example                                                                        | Description                                                                                                                                                               |
|--------------|---------------------|----------------|--------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `body`       | Request / Response  | `String`       | *(empty)*                                                                      | Request/response body.                                                                                                                                                     |
| `headers`    | Request / Response  | `List<String>` | [<br>  `"Content-Type: application/json"`,<br>  `"Authorization: Bearer ..."`<br>] | List of headers.                                                                                                                                                           |
| `params`     | Request             | `List<Map>`    | [<br>  `{name: "foo", value: "bar"}`<br>]                                      | List of URL parameters. Only used in request scripts.<br>Response scripts will receive an empty list.                                                                     |
| `statusCode` | Response            | `Numeric`      | `500`                                                                          | Response status code. Only used in response scripts.<br>Request scripts will receive any number or `undefined`.                                                           |
| `reasonPhrase` | Response          | `String`       | `Internal Server Error`                                                        | Response reason phrase. Only used in response scripts.<br>Request scripts will receive an empty string or `undefined`.                                                    |
| `url`        | Request / Response  | `String`       | `https://victim-site.com`                                                      | The URL of the request.                                                                                                                                                    |
| `messageId`  | Request / Response  | `Numeric`      | `0`                                                                            | Links a response to its originating request.<br><br>For calls made directly from the **Stripper preview** or via the context menu **Decrypt**, this value will be `-1`.  |

# `decrypt` function
This function is called whenever the data needs to be displayed in plain text to the pentester. Either inside the proxy (once the endpoint is added to the extension's scope) or when the `decrypt` menu is used)

# `encrypt` function
>[!important]
>This function is only implemented in request scripts

This function is called before the request is sent to the server, as the plain-text request modified by the pentester needs to be re-encrypted for the server to process it correctly