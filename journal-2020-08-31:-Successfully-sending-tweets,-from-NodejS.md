Not much to say beyond this comment:

- https://github.com/easoncxz/twitanalysis/issues/4#issuecomment-683727070

Perhaps to rant a little about `node-oauth`:

# What is the library API, dammit?

I don't think this library has any documentation at all. They only gave an example that makes an HTTP GET request; it's not at all clear how a POST/PUT request, where an HTTP request body may be provided, should be made.

In order to find the information I needed, I basically didn't think and just went straight-up ruthless: I cloned the repo, and opened up my usual development tooling on it, and basically browsed the code as if I wrote it. I made use of my usual tools, like vim, fzf, ag.

In particular, I have no idea about the type-signature of the callback for receiving the HTTP response. Look at this:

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

It really is just a waste of time for me to need to dig up very basic information about the library API for the `oauth` npm package like this. Here's to hoping for a world where the library API documentation, at least the TypeScript-inferred types, is automatically generated into HTML and hosted as a website somewhere. (ahem, [Hackage](http://hackage.haskell.org/package/base-4.14.0.0/docs/Data-List.html)…)