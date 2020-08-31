Not much to say beyond this comment:

- https://github.com/easoncxz/twitanalysis/issues/4#issuecomment-683727070

Perhaps to rant a little about [`node-oauth`](https://github.com/ciaranj/node-oauth) (identified as the `oauth` package on npm):

# What is the library API, dammit?

I don't think this library has any documentation at all. They only gave an example that makes an HTTP GET request; it's not at all clear how a POST/PUT request, where an HTTP request body may be provided, should be made.

In order to find the information I needed, I basically didn't think and just went straight-up ruthless: I cloned the repo, and opened up my usual development tooling on it, and basically browsed the code as if I wrote it. I made use of my usual tools, like vim, fzf, ag.

In particular, I have no idea about the type-signature of the callback for receiving the HTTP response. Look at this code sample [from their README](https://github.com/ciaranj/node-oauth):

```javascript
oauth.get(
    'https://api.twitter.com/1.1/trends/place.json?id=23424977',
    'your user token for this app', //test user token
    'your user secret for this app', //test user secret
    function (e, data, res) {
        if (e) console.error(e);
        console.log(require('util').inspect(data));
        done();
    }
);
```

Even having read the source-code for `node-oauth` for a few minutes, I still have a bunch of questions:

- What is the type of `e`?
- What is the type of `data`?
- What is the type of `res`?

First I made the following blind guess:

- `e: Error`
- `data: string`
- [`res: http.ServerResponse`](https://nodejs.org/api/http.html#http_class_http_serverresponse)

Then, after trying to run `yarn tsc`, TypeScript warned me that there are no known types installed for the `oauth` package. Fine, `yarn add -D @types/oauth`. Then TypeScript basically spit-out the bit of inferred types I really wanted:

- `e: { statusCode: number; data?: any; }`
- `data: string | Buffer | undefined`
- `res: http.IncomingMessage | undefined` (link to nodejs docs on [`IncomingMessage`](https://nodejs.org/api/http.html#http_class_http_incomingmessage))

**Even with** this TypeScript-checked information, there are still remaining questions:

- How come something returned by NodeJS's `https` module returned some type from `http`?

Look at this excerpt from `node-oauth` source: (I ordered it from innermost to outermost by call-order)

```javascript
var http= require('http'),
    https= require('https');

// ... omitted ...

exports.OAuth.prototype._createClient= function( port, hostname, method, path, headers, sslEnabled ) {
  // ... omitted ...
  var httpModel;
  if( sslEnabled ) {
    httpModel= https;
  } else {
    httpModel= http;
  }
  return httpModel.request(options);
}

exports.OAuth.prototype._performSecureRequest= function( oauth_token, oauth_token_secret, method, url, extra_params, post_body, post_content_type,  callback ) {
  // ...
  var request;
  if( parsedUrl.protocol == "https:" ) {
    request= this._createClient(parsedUrl.port, parsedUrl.hostname, method, path, headers, true);
  }
  else {
    request= this._createClient(parsedUrl.port, parsedUrl.hostname, method, path, headers);
  }
  // ...
}

exports.OAuth.prototype._putOrPost= function(method, url, oauth_token, oauth_token_secret, post_body, post_content_type, callback) {
  // ...
  return this._performSecureRequest( oauth_token, oauth_token_secret, method, url, extra_params, post_body, post_content_type, callback );
}

exports.OAuth.prototype.post= function(url, oauth_token, oauth_token_secret, post_body, post_content_type, callback) {
  return this._putOrPost("POST", url, oauth_token, oauth_token_secret, post_body, post_content_type, callback);
}
```

Looks like it's trying to abstract over whether requests are made via HTTP or HTTPS. So I specifically ctrl-f'ed around the documentation page for NodeJS's [http](https://nodejs.org/api/http.html) and [https](https://nodejs.org/api/https.html) modules. Nope --- no indication of an answer of why `http.IncomingMessage` was involved in API calls into the `https` module. I'm not super fluent with NodeJS, so I don't know what's going on. I might just be missing something, but beginners have dignity too, right?

It really is just a waste of time for me to need to dig up very basic information about the library API for the `oauth` npm package like this. Here's to hoping for a world where the library API documentation, at least the TypeScript-inferred types, is automatically generated into HTML and hosted as a website somewhere. (ahem, [Hackage](http://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html)…)

# Next steps

Basically this comment:

- https://github.com/easoncxz/twitanalysis/issues/4#issuecomment-683727070

I.e., to transplant the implementation from `node-oauth` over to `fetch`, using some other OAuth 1.0a request-signing library instead. I'm looking at [`oauth-1.0a`](https://github.com/ddo/oauth-1.0a) as before.

- It is the recommended in-browser library [by the OAuth official website](https://oauth.net/1/).