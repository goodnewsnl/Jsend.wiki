# How to use
You can use JSend.js in a couple of ways. JSend.js has 4 API methods. One main `.request()` method, and three aliases for `.get()`, `.post()` and `.jsonp()` which alias the `type` property of the config. But more of that in the [API](https://github.com/e-sites/Jsend/wiki/API) documentation.

## Setting up a request
JSend allows you to configure several options when firing a request. The `.request()` method accepts one parameter with a config object in which the options for the request are added.

How to fire a basic AJAX GET request:
```js
JSend
    .request({
        type: 'get', // Sets up an AJAX GET request
        url: '/foo/bar', // URL to fetch from
        data: 'foo=bar&baz=123' // Data to send with request
    })
```

The JSend API methods *always* return a Promise. These Promises can be handled in two ways according to the Promise spec:
```js
JSend
    .request(config) // Calls the request with the request config
    .then(successHandler, errorHandler); // In case you only need one .then() call, add one success and one error callback

// OR

JSend
    .request(config)
    .then(successHandler1) // In case you need more .then() calls.
    .then(successHandler2) // This allows you to manipulate the data through various callbacks
    .then(successHandler3) 
    .catch(errorHandler); // And finally handle an error if it has occurred in one of the previous callbacks
```

Due to the way Promises work, you _cannot_ chain multiple requests. For each new request, fire a new `JSend.request()` method.

## Browser compatibility
* Safari 7.1+
* Firefox 29+
* Chrome 33+
* MS Edge
* IE 8-11 (with ES5 / Promise polyfill)

As this JSend.js release is a complete rewrite and uses Promises and some ES5 methods, older browsers need to have these features polyfilled. Using an ES5 polyfill, like [ES5 shim](https://github.com/es-shims/es5-shim), and a Promise polyfill, like [NPO](https://github.com/getify/native-promise-only), support for IE 8-11 can be added because they don't support Promises. I have not tested all older browsers with these polyfills, though they _should_ work. 

## Bugs / issues / feature requests
If JSend.js doesn't work as expected, please refer to the browser compatibility table above. If it doesn't work out of the box, you could need a polyfill. If it still doesn't work after adding the polyfill(s), it's most likely an issue with the polyfill rather than with JSend.js. But do give me a heads up if you feel the issue lies with JSend.js. In that case, [file a bug report](https://github.com/e-sites/Jsend/issues).

If you would like to have a feature added, use the same link as above and propose your feature. Optionally, you could add a pull request with the added feature so it can be reviewed and merged.