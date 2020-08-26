I almost lost my Github streak today. Well, I guess the motivation to keep the streak did indeed push me to do some useful work. I tried out:

- the [`oauth-1.0a`](https://www.npmjs.com/package/oauth-1.0a) library,
- the [`node-fetch`](https://www.npmjs.com/package/node-fetch) library,

and together, I was able to string together a simple, everything-hardcoded nodejs script that makes an authenticated call to the Twitter API on my behalf.

# Preparation

As per OAuth 1.0a, in order to make a signed/authenticated request, the following information is needed:

- a Consumer Key and its corresponding Secret
- an Access Token and its corresponding Secret

In order to obtain these strings, the following pages are relevant:

- Twitter developer app console, to get your app's Consumer Key & Secret: https://developer.twitter.com/en/apps/
    - It also offers to generate an Access Token and Secret for you, saving you from doing the "3-legged OAuth authorisation flow" manually (or via your own code).

I then look for an endpoint that requires authentication. I found this one:

- [GET statuses/home_timeline](https://developer.twitter.com/en/docs/twitter-api/v1/tweets/timelines/api-reference/get-statuses-home_timeline)

![image](https://user-images.githubusercontent.com/1837369/91313389-6ed4a200-e809-11ea-8356-2678f7b8db3e.png)

(As you can see above, "Requires authentication?" says "Yes (user context only)".)

And just checking that indeed the OAuth authentication string should indeed be passed via an HTTP header:

- [Authorizing a request](https://developer.twitter.com/en/docs/authentication/oauth-1-0a/authorizing-a-request)

![image](https://user-images.githubusercontent.com/1837369/91313418-785e0a00-e809-11ea-93d8-a97b8da44f15.png)

(The screenshot of a curl-like syntax does suggest that a header of the form `Authorization: OAuth oauth_someparam=...` should be used. Good!)

# Running experiments

First, I use the nodejs REPL to prepare an HTTP request that I should make:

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

# Next steps

- try out the same thing in the browser,
- read more about the implications of running OAuth 1.0a in the browser (e.g. how should I get my consumer secret to the browser, if I even should at all?),