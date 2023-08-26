# Developing an extension

## Contents
1. [Introduction](#introduction)
2. [Extension lifecycle](#extension-lifecycle)
3. [Getting started](#getting-started)
4. [Development](#development)
    1. [Before you start](#before-you-start)
    2. [Extension structure and API](#extension-structure-and-api)
5. [Testing](#testing)
6. [Publishing](#publishing)


## Introduction
Extensions are a way to add your Booru to Ibuki booru browser.
The main purpose of an extension is to connect to some REST API and provide a way to search for images and get their metadata. But, of course, you can even create a crawler-like extension that will parse naked HTML.

## Extension lifecycle
When your extension is added to Ibuki, it will be loaded, saved to special directory and initialized. Initialization is basically a call to `eval()` like a JavaScript console. Every single extension in ran in a separate context, so you can't access other extensions' variables, but you can access Ibuki's API, which is described in [Type reference](Type reference).

Before extension is added to Ibuki, it runs a quick check on whether the extension contains any `eval()` or `sendMessage()` function calls. If there are any, the extension simply won't load as I personally deem these functions not required for the extension developer to be used. If you think that you need to use these functions, please, open an issue and explain why.

## Getting started
To start creating an extension you need to follow these simple steps:

0. Make sure you have Git and Node.js installed
1. Make a folder to store cloned repositories
2. Clone branches `master` and `compiler` from [Night-Sky-Studio/ibuki-extensions](https://github.com/Night-Sky-Studio/ibuki-extensions) 
```shell
cd <your folder>
git clone "https://github.com/Night-Sky-Studio/ibuki-extensions" -b "master" "master"
git clone "https://github.com/Night-Sky-Studio/ibuki-extensions" -b "compiler" "compiler"
```
3. Install dependencies for `compiler`
```shell
cd compiler
npm install
```
4. Create your file in `master/extensions` folder. You can use `master/template.js` as a template to get started.
```shell
cd master/extensions
touch MyExtension.js
```
5. [Develop your extension](#development)
6. [Test your extension](#testing)
7. [Publish your extension](#publishing)

## Development
### Before you start
Before developing your extension, make sure that you are familiar with the REST API or the HTML structure of the website you are going to use. If you are not, you can use [Postman](https://www.postman.com/) to test the API or [Chrome DevTools](https://developers.google.com/web/tools/chrome-devtools) to inspect the HTML structure. Usually, all major boorus have their API documented pretty well (Danbooru, E621), but there are some exceptions even here (like Gelbooru). Some boorus don't have REST API at all (like Rule34), in this case you should consider parsing an entire HTML page.

#### TODO
In future Ibuki will be able to make `POST`, `PUT`, `PATCH` and `DELETE` requests, so even moderating/contributing to a booru would technically be possible if the extension developer will decided to implement these features and if the API supports this.

### Extension structure and API
To make a minimal working extension you only need to have the following things:
1. `Extension` object

    A proper implementation of an `Extension` object would look like this:
    ```javascript
    const Extension = {
        name: "Danbooru",
        kind: "nsfw",
        api_type: "json",
        base_url: "https://danbooru.donmai.us",
        tags_separator: " ",
        rate_limit: 10,
        network_access: true,
        version: "1.0.0.0",
        icon: "https://danbooru.donmai.us/packs/static/images/danbooru-logo-128x128-ea111b6658173e847734.png"
    }
    ```
    More at [Type reference#extension](Type reference#extension).

2. `GetPosts()` function

    This function will take some parameters, the fetch data from the booru API and return a stringified result of an array of [posts](Type reference#Post).

    #### TODO
    The stringification is technically not required and is only used as a precaution to avoid poorly escaped characters. Needs more testing, probably in future it would be possible to return pure JavaScript objects.

    More at [API#GetPosts](API#GetPosts).

## Testing
To test your extension you need to run the `compiler`. It's basically a suite of tests based on Node.js Mocha library. To run the tests, you need to run the following command:
```shell
cd compiler
npm run test
```

## Publishing
Before you publish your extension, make sure that the compiler can process your extension and all the tests are passing. Create a folder `release` alongside folders `master` and `compiler` and run compiler using `npm run build`.

After you made sure of that, you can open a pull request to the `master` branch with your extension. After review, your changes are going to be merged with the main repo and automatic build will add your Extension to Ibuki, where it can be downloaded by the end user.