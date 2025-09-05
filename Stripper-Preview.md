# Stripper preview

<p align="center">
<img width="786" height="685" alt="image" src="https://github.com/user-attachments/assets/ae67434d-981f-4811-9996-d0b084066cc8" />
</p>


The **Stripper Preview** is a tab that only appears when you select a request or response within the stripper scope.

>[!note]
>The first time you add an endpoint to the scope, Burp won't immediately show the `Stripper tab`. To fix this, switch to another request, then go back to the original request. You should now see the new `Stripper tab`.

In this tab, you can test the script’s output and debug its behavior.

### 1. Request/Response Editor

The top panel contains the original request or response, and its contents can be modified. This is the content that will be passed to the script, and modifying it here will not affect the original raw content.

### 2. Output Editor

The bottom-left panel displays the output after running the script using the content from the request/response editor.

### 3. Error and Debug Editor

The bottom-right panel is a text box where the output of `console.error` will be shown, along with any generic errors.


