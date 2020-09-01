Picking up where I left off yesterday:

- https://github.com/easoncxz/twitanalysis/issues/4#ref-commit-890a995

Basically, now that I'm certain that Twitter's API wants `Content-Type: application/x-www-form-urlencoded`, I just need to figure out how to do this very basic and commonplace operation using `fetch`.

# Implementation plan

1. Express an HTTP request in a form that [`oauth-1.0a`](https://www.npmjs.com/package/oauth-1.0a) understands, then collect the HTTP header string with the OAuth signature from the `oauth.toHeader` API.
1. Express the same HTTP request in a form that [`fetch`](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) understands, including the `Authorization` header obtained from the previous step.

# A fine point

There is, however, a rather delicate step that I need to get right, captured in the phrase **"the same HTTP request"** above. I'm passing inputs completely separately to:

- `oauth.authorize(request, token)` from `oauth-1.0a`, and
- `fetch(url, requestInit)`

Because the `Authorized` HTTP header I obtained from `oauth-1.0a` is specific to a particular byte-for-byte combination of:

- the URL
- the HTTP method (apparently in all-caps, e.g. `POST`), and
- the HTTP body (as a JavaScript string, Buffer, or a few other possible formats)

I need to make sure that the arguments I pass to the two APIs actually express the exact same HTTP request conceptually.

# Related reading

- our handy `oauth-1.0a` library: ([Github repo](https://github.com/ddo/oauth-1.0a), [npm](https://www.npmjs.com/package/oauth-1.0a))
  - library from the same author, layered on top of `oauth-1.0a`: [`oauth-request`](https://github.com/ddo/oauth-request)
- the ancient `request` library: ([Github repo](https://github.com/request/request#requestoptions-callback), [npm](https://www.npmjs.com/package/request#examples))
- MDN docs about `fetch`: ([introduction](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API), [reference](https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/fetch))
- A general guide to `application/json` versus `application/x-www-form-urlencoded`: ([someone's dev.to blogpost](https://dev.to/bcanseco/request-body-encoding-json-x-www-form-urlencoded-ad9))
- A bunch of official pages about "percent-encoding", none of which is actually like relevant, but nonetheless good to have collected all in one list:
  - Twitter's docs: https://developer.twitter.com/en/docs/authentication/oauth-1-0a/percent-encoding-parameters
  - MDN docs (with table): https://developer.mozilla.org/en-US/docs/Glossary/percent-encoding
  - MDN docs (`encodeURIComponent`): https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent
  - RFC 3986, on URIs: https://tools.ietf.org/html/rfc3986 (I be damned if I need to actually mull over this)

# Checking how `oauth-1.0a` interprets its parameters

Again, just like almost every single JavaScript library I've worked with, I'm struggling with "what the types are". Look at this excerpt from a code sample [from the `oauth-1.0a` README](https://github.com/ddo/oauth-1.0a):

```javascript
const request_data = {
    url: 'https://api.twitter.com/1/statuses/update.json?include_entities=true',
    method: 'POST',
    data: { status: 'Hello Ladies + Gentlemen, a signed OAuth request!' },
}

// ...

request(
    {
        url: request_data.url,
        method: request_data.method,
        form: oauth.authorize(request_data, token),   // Look, this line is important!
    },
    function(error, response, body) {
        // Process your data here
    }
)
```

Forget about what the `(error, response, body)` is for the callback; of course I don't know their types either, but in this case it doesn't matter; we're focusing on the **request** side, not the response side. The big question is: how does `oauth-1.0a` interpret a JavaScript object like...

```javascript
{ status: 'Hello Ladies + Gentlemen, a signed OAuth request!' }
```

... into a byte-sequence (or at least a JavaScript string or Buffer) as an HTTP request body?

Presumably, the top-level `request(...)` call is a call to the [`request`](https://github.com/request/request) library, so let's compare the docs from `request`: (see the well-named section on [x-www-form-urlencoded](https://github.com/request/request#applicationx-www-form-urlencoded-url-encoded-forms); I re-formatted the code sample)

```javascript
request.post(
    {
        url:'http://service.com/upload',
        form: { key: 'value' }             // Look here; this is the important line
    },
    function (err,httpResponse,body) {
        /* ... */
    }
)
```

So, it appears that `request` receives an object as a `Record<string, string>` ([in TypeScript terms](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeystype)) that specifies the key-value pairs for a request body of `Content-Type: application/x-www-form-urlencoded`. Since there are these two lines that match:

```javascript
// oauth-1.0a code sample:
        form: oauth.authorize(request_data, token),
// request.post sample:
        form: { key: 'value' }
```

it means that `oauth.authorize()` returns `Record<string, string>`. Ok, that makes sense; the samples are matching up, and indeed purports to craft a request in a shape that I want. Now let's analyse the more important part: the parametres to `oauth.authorize()`. Here's the code from `oauth-1.0a`'s README again: (re-excerpted)

```javascript
const request_data = {
    url: 'https://api.twitter.com/1/statuses/update.json?include_entities=true',
    method: 'POST',
    data: { status: 'Hello Ladies + Gentlemen, a signed OAuth request!' },
}

/* ... */     oauth.authorize(request_data, token)      /* ... */
```

Now that we know that `.authorize()` returns a `Record<string, string>` with `application/x-www-form-urlencoded` semantics, it seems quite possible and plausible that there is no significance to the choice of using `data` as the key in the `request_data` object. Similar to yesterday, I straight-up cloned the `oauth-1.0a` repo, dug through it using vim, and found these code excerpts:

```javascript
/**
 * OAuth request authorize
 * @param  {Object} request data
 * {
 *     method,
 *     url,
 *     data
 * }
 * @param  {Object} key and secret token
 * @return {Object} OAuth Authorized data
 */
OAuth.prototype.authorize = function(request, token) {
    // ...

    if(!request.data) {
        request.data = {};
    }

    // ...
    oauth_data.oauth_signature = this.getSignature(request, token.secret, oauth_data);
    return oauth_data;
}

// a few call-stack frame inwards into `this.getSignature`: (`request` still refers to the same object as above)

        base_string_data = this.sortObject(this.percentEncodeData(this.mergeObject(oauth_data, this.mergeObject(request.data, this.deParamUrl(request.url)))));
```

So it's clear that `request.data` is indeed given significance **within** the `oauth-1.0a` library, and has nothing to do with whether the HTTP request is expressed in `application/json` or in `application/x-www-form-urlencoded`.

A side-rant: the return-type in the above JSDoc is totally useless. It should have said:

```
 * @return {Object} an object suitable to be passed as the value under the `form` key of the object in the first parameter to a call to `request()` from the `request` npm package
```

or perhaps more succinctly,

```
 * @return {Object} the `form:` option to `request()`, for an `application/x-www-form-urlencoded` request.
```

# Crafting the correct parameters for `fetch`

Basically, the big mistake I made previously was that I mistakenly thought the DOM `FormData` class was about `application/x-www-form-urlencoded`, whereas it's actually about `multipart/form-data`. The class I wanted was `URLSearchParams`. Here's the key StackOverflow post that pointed me in the right direction:

- [How do I post form data with fetch api?](https://stackoverflow.com/questions/46640024/how-do-i-post-form-data-with-fetch-api)

Once I realised that `URLSearchParams` seems like the right format, the reference docs then made sense for me:

- MDN on `FormData` and `URLSearchParams` being both accepted as part of `init.body` in `fetch(resource, init)`: ([API reference](https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/fetch))

Previously I have got lost in pages like

- https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/POST
- https://developer.mozilla.org/en-US/docs/Glossary/percent-encoding
- https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent

And chased red-herrings like: (i.e. pages that are talking about similar-enough issues to mine, but actually turned out to be irrelevant)

- https://github.com/lquixada/cross-fetch/issues/2
- https://github.com/github/fetch/issues/601
- https://stackoverflow.com/questions/48876058/using-fetch-api-with-cross-fetch-polyfill-to-upload-file-on-file-input-change

and `oauth-1.0a` source code like:

```javascript
OAuth.prototype.percentEncode = function(str) {
    return encodeURIComponent(str)
        .replace(/\!/g, "%21")
        .replace(/\*/g, "%2A")
        .replace(/\'/g, "%27")
        .replace(/\(/g, "%28")
        .replace(/\)/g, "%29");
};
```

and thought "there's no way I need to wrangle percent-encoding myself by hand because `fetch` doesn't come with something built-in".

Sure enough, `URLSearchParams` it is.

# All pieced together

I made this commit:

- https://github.com/easoncxz/twitanalysis/issues/4#ref-commit-890a995

Which is the code that sent this tweet:

- https://twitter.com/easoncxz/status/1300755387461689345

# Next steps

The next steps are very clear:

- Clean up my implementation over a `oauth-1.0a`/`fetch` combo to expose a nicer API for the rest of my app, then
- Maybe wire up the API call with some UI elements so that I can click things rather than run CLI commands or REPL statements.