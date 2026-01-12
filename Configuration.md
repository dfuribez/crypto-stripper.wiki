# Stripper Configuration
<p align="center">
<img src="https://github.com/user-attachments/assets/eb5e690a-c7ee-404d-83f5-6a523c931d77">
</p>


| Index              | Name | Description |
| :----------------: | :------ | :---- |
| 1 |   Scripts   | Here you can select the scripts that will handle the transformations to perform on the requests and responses. You can enable the transformations by selecting the corresponding checkbox <br><br> If the `Force interception of in-scope` checkbox is selected, all endpoints within the Stripper scope will be intercepted, even if the proxy is set not to intercept traffic |
| 2 | Global paths | Here you can select the paths to the Python and Node binaries, these paths are used by Stripper to run the corresponding script in the case no `Project path` is selected.|
| 3 | Project paths | Same as Global paths, but this selection affects only the current Burp Suite project. If no path is selected, Stripper will use the path set in the `Global Paths` section |
| 4 | Scope list | When a request to an endpoint in this list is detected, the extension will run the corresponding script. |
| 5 | Black list | This is the list of endpoints that will not be intercepted, like the Burp's `do not intercept` function, but applied to the specific endpoint |
| 6 | Force intercept list | This is the list of the endpoints that will be intercepted even if the proxy is set not to intercept traffic |
| 7 | Script templates | Here you can download the appropriate template in the language of your choice |
| 8 | Settings | Here you can reset, import or export the current settings |

# Adding endpoints to the scope

## Via contextual menu

This method adds the current endpoint to the selected scope. Regular expressions are not supported.

<p align="center">
<img src="https://github.com/user-attachments/assets/f7344844-43c2-491d-b1f3-62f0c7daaa7b" />
</p>

## Main tab
In the main tab, each scope section includes a textbox for defining endpoints. This method supports regular expressions.

<p align="center">
<img src="https://github.com/user-attachments/assets/40fb461c-fc01-4aab-8114-ffb2be045684" />
</p>
