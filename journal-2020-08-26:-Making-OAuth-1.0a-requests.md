I almost lost my Github streak today. Well, I guess the motivation to keep the streak did indeed push me to do some useful work. I tried out:

- the [`oauth-1.0a`](https://www.npmjs.com/package/oauth-1.0a) library,
- the [`node-fetch`](https://www.npmjs.com/package/node-fetch) library,

and together, I was able to string together a simple, everything-hardcoded nodejs script that makes an authenticated call to the Twitter API on my behalf. First, I use the nodejs REPL to prepare an HTTP request that I should make:

```
 % node
Welcome to Node.js v14.1.0.
Type ".help" for more information.
> const o = require('./src/oauth-client');
undefined
> let req = o.prepareRequest()
undefined
> req
[
  'https://api.twitter.com/1.1/statuses/home_timeline.json',
  {
    headers: {
      Authorization: 'OAuth oauth_consumer_key="tvVqKVtbXr8S48qak9Dyc4TUC", oauth_nonce="P9E4R9WxJmABdU7Vv4WtWX9y8r3VTVZP", oauth_signature="9vJJ6QtQYMZ4yVH7NFk9UYaA6M4%3D", oauth_signature_method="HMAC-SHA1", oauth_timestamp="1598449701", oauth_token="243138168-3p6qVhDCtkKMcfHIc3g7dGhY9Dc9D1jf9Ar4bTbw", oauth_version="1.0"'
    }
  }
]
>
```

Since OAuth 1.0a is secure even over HTTP without TLS, it's no biggie if I posted an excerpt of a real `curl` call authenticated for my Twitter account, with no keys censored. Here is a call to `curl`, with parameters copy-pasted by hand from the output above:

![image](https://user-images.githubusercontent.com/1837369/91311740-89a61700-e807-11ea-9559-710fc2ff1874.png)

Since `curl` works, making an equivalent request using `fetch` should work. Here's a sight of it working:

![image](https://user-images.githubusercontent.com/1837369/91311212-ece37980-e806-11ea-8829-d16629bc4473.png)

Don't worry! I read all my OAuth-related secret keys from either git-ignored files or environment variables; nothing sensitive is committed into the repo, even for this small demo script.

The next step is to:

- try out the same thing in the browser,
- read more about the implications of running OAuth 1.0a in the browser (e.g. how should I get my consumer secret to the browser, if I even should at all?),