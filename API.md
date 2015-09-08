# API
**JSend 2** has a simple and concise API to setup your JSON requests.

## Methods
**JSend 2** has four methods. One main .request() method and three aliases for each type of request it can do.

Methods              | Parameter
---------------------|------------------
.request(options)    | Object
.get(options)        | Object (aliases `type: 'get'`) <sup>*1</sup>
.post(options)       | Object (aliases `type: 'post'`) <sup>*1</sup>
.jsonp(options)      | Object (aliases `type: 'jsonp'`) <sup>*1</sup>


## Options
Option               | Type             |  Value            | Default
---------------------|------------------|-------------------|-----------
type                 | **String** | One of `get`, `post`, or `jsonp`. <sup>*2</sup> | `'get'`
url                  | **String** | URL to fetch from.                | `''`
data                 | **String\|Object** | Request data to send, in a string `foo=bar&baz=123` or object `{foo: 'bar', baz: 123}` | `''`
timeout              | **Number** | Timeout in ms for the AJAX request to time out. 0 means no timeout is set. <sup>*3</sup> | `0`
headers              | **Object** | Request headers to send with AJAX requests in `key: value` format, where the key is the header and value the value of the header <sup>*3</sup> | `{}`

<sup>*1</sup>: Only needed with `.request()`. The other methods alias this option.

<sup>*2</sup>: No need for the `type` property in the options as this method aliases that option.

<sup>*3</sup>: Only works for `type: 'get'` or `type: 'post'` as these options can only be used with AJAX, not with JSONP.