# How symmetric encryption works?
In symmetric encryption, only one key is shared between the two parties, the same key is used to encrypt and decrypt the message.
This presents a weakness: since we always have access to the client, we can (some times with some effort) obtain the key.

# Implementations
There are a few ways symmetric encryption can be implemented:
1. Static key: the key is hardcoded and remains the same
2. Randomly generated key: A new key is generated for each session or request.

Since the first scenario is trivial, we will focus on the second one. There are two possible approaches:

1. *Force the client to use a static key*: For web applications, this can be done using Burp Suite's match and replace feature or the browsers script's override. For mobile  applications, the app must be recompiled with the new key, or a tool like Frida can be used.
2. *Work with the request as is*: Intercept the generated key and decrypt/encrypt on the fly.  

# Steps
1. Locate the key.
2. Write a Stripper script.

>[!note]
>In this example we won't be forcing a static key.

# Playground
We will be focusing on the `Random KEY` section of the <a href="https://github.com/dfuribez/crypto-sripper-playground" target="_blank">playground</a>