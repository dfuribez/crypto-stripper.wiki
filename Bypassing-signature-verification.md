Sometimes developers try to ensure the request hasn't been tampered with by signing it. As with encryption, this is a process that must be done on the client side so it can be bypassed.

# Steps
1. Determine how the application is signing the requests.
2. Write a `Stripper` script to generate a new signature every time the request is modified

# Playground
Here, we will take a look at the `Signature` section of the [playground](https://github.com/dfuribez/crypto-sripper-playground).

## How the application is signing the request

