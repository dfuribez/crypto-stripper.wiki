# Debugging


Once an endpoint is in the Stripper scope, everything you see is the result of running the `decrypt` function for requests or the `encrypt` function for responses.

The `encrypt` function is called under the hood before the request is sent to the server. Therefore, please use the [Stripper preview](https://github.com/dfuribez/crypto-stripper/wiki/Stripper-Preview) to debug your script and make sure everything is working to avoid unwanted behavior.

Now, if you need to see what is actually being sent to the server, take a look at Burp's `Logger` tab. There, you can view the request after the `encrypt` function has been called.
