This is a tutorial on how to get started with [Solid](https://solid.inrupt.com/).

This tutorial will cover Solid data pod usage.

Based on https://github.com/solid/userguide.

All information in this document is based on [Node Solid Server](https://github.com/solid/node-solid-server) release 5.1.x. Things might be different in future releases, and in different Solid implementations.

## Requirements

You will need the following to follow this tutorial:

* Any modern Web browser

## Steps

1. Creating a Solid account
2. Data browser overview
3. Sharing a document
4. Using Solid apps

### 1. Creating a Solid account

In this first step, we're going to register for a new Solid account, which includes a *data pod* and a *WebID*.
While people are encouraged to self-host their account, there are a few public services available to host such an account, which are useful for quickly testing things.

#### 1.1. Filling in the form

For this tutorial, we are going to create an account at either https://inrupt.net/ or https://solid.community/. Feel free to choose either one of them.

Registration is quite straightforward. Just click the register button on the index page, and fill in the form.

You can leave the _External WebID_ field empty. This field can be used if you already have a WebID, and you just want to create an new data pod, and link your existing WebID to it. This is out of scope for this tutorial.

#### 1.2. Your pod and WebID

After registering, you will obtain a *data pod* and a *WebID*.

* **Data pod** location: `https://<username>.inrupt.net` or `https://<username>.solid.community`
* **WebID** location: `https://<username>.inrupt.net/profile/card#me` or `https://<username>.solid.community/profile/card#me`

These pages should looks something like this:

![Pod](https://raw.githubusercontent.com/comunica/Tutorial-Solid-Getting-Started/master/screenshots/pod.png)
![WebID](https://raw.githubusercontent.com/comunica/Tutorial-Solid-Getting-Started/master/screenshots/webid.png)

#### 1.3. Logging in

When visiting your data pod or WebID, you will see a _Log in_ button. After clicking it, a popup will open that asks for an _identity provider_. This allows you to choose _where_ your WebID is located. As the current host is our identity provider, it will be shown as default identity provider, as something like `<username>.inrupt.net` or `<username>.solid.community`. After selecting the identity provider, you will be redirected to that provider, which will promt you for the username and password that you just registered with. Once your details are entered successfully, you will be logged in.

Note that you can log in with your WebID on other people's pods and profiles as well. By default, you will only be permitted to modify things in your own pod, unless other people give explicit permissions to you. How this can be done will be explained later in this tutorial.

### 2. Data browser overview

TODO: explain mashlib: https://github.com/linkeddata/mashlib

#### 2.1. Profile

TODO

#### 2.2. Chat

TODO

### 3. Sharing a document

TODO: create an RDF file and share it.

### 4. Using Solid apps

TODO: https://generator.inrupt.com/welcome, dokieli