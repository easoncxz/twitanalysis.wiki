Issue #7 is solved:

- https://github.com/easoncxz/twitanalysis/issues/7#issuecomment-691138929

There is a long story to tell here…

# Nomenclature

There are at least two different Haskell modules, from two separate Hackage packages, that talk about HTTP requests and responses, in a different way:

- module [`Network.HTTP.Client`](https://www.stackage.org/haddock/lts-16.13/http-client-0.6.4.1/Network-HTTP-Client.html) from the `http-client` and `http-types` series of packages.
  - These modules are relatively low-level, and are related to **implementations**: e.g. making HTTP requests would involve crafting a `Request` value from this module.
- module [`Network.Wai`](https://www.stackage.org/haddock/lts-16.12/wai-3.2.2.1/Network-Wai.html) from the `wai` package.
  - This module is more of an **interface**, and less of an implementation. Implementations of this interface include other packages like [Warp](https://www.stackage.org/haddock/lts-16.14/warp-3.3.13/Network-Wai-Handler-Warp.html) and (after a few layers of wrapping) [Scotty](https://www.stackage.org/haddock/lts-16.12/scotty-0.11.6/Web-Scotty.html)

Since what I'm trying to do here is a kind of proxy-like structure, where from within the same function, I want to be an HTTP server on one side (the side that faces the TwitAnalysis frontend JS app), and an HTTP client on the other side (the side that faces the Twitter API server), I will be involving **both** the `Request` and `Response` types from **both** the HTTP and Wai packages.

In order to be clear which ones are which, I will be using only qualified-names for the scope of this article. That is, these four names:

- `Wai.Request`
- `Wai.Response`
- `HC.Request`
- `HC.Response`

Here `HC` stands for "HTTP Client".

# Main idea: cherry-pick stuff from an incoming request

The `doUpstreamRequest` function I copy-pasted from [`http-proxy` source code](https://hackage.haskell.org/package/http-proxy-0.1.1.0/docs/src/Network.HTTP.Proxy.html#doUpstreamRequest) somehow doesn't work out-of-the-box. I'm not sure why, but I keep getting error-conditions like:

- a truncated HTTP request body arriving at my TwitAnalysis frontend,
- an seemingly-empty HTTP request body in the request made to Twitter APIs (as per [yesterday's journal](https://github.com/easoncxz/twitanalysis/wiki/journal-2020-09-10:-Getting-very-very-stuck-with-the-passthru-OAuth-proxy-idea)), where Twitter returns an error message saying some mandatory param which I was trying to pass was not present, or
- "Authorization error" from Twitter's API responses, an indication that perhaps the request body that formed part of the OAuth request-signing signature base string isn't the same request body that is actually sent over the wire.

Basically, there seems to be some problem with how the HTTP request/response bodies are threaded around.

On the other hand, my single-purpose hand-crafted `HC.Request` for sending a tweet via the [POST statuses/update](https://developer.twitter.com/en/docs/twitter-api/v1/tweets/post-and-engage/api-reference/post-statuses-update) Twitter API endpoint seems to be working fine, and I've sent quite a few tweets that way already:

- https://github.com/easoncxz/twitanalysis/issues/7#issuecomment-688841415

The contrast between the one working case and the other not-working case brews this idea:

- What if instead of trying to do a systematic replica of the HTTP request coming from the TwitAnalysis frontend and send that to the Twitter API, I just pick out a small number of known-relavant bits of the `Wai.Request` coming from my TwitAnalysis frontend, like the request method, path, Content-Type, and request body?

Surely Twitter cannot know whether my `HC.Request` is hand-crafted or pieced together using bits from a `Wai.Request`? That is the main idea. (Spoiler: in the end, this idea worked, though not without weird unexplained quirks.)

# Enumerating solutions

I don't know enough about the nitty-gritty of HTTP as a protocol, so I'll have to basically search the solution space between my requests that worked, and my requests that didn't work.

## Dimension 1: HTTP headers

The main parameter that I'm tweaking is "which HTTP headers to forward through?"

There are several options:

- **Just all of them**. This seems to have caused some issues, the least of which is the `Host` header which matched my server's host rather than Twitter API's host. Cookies, Content-Length, and gzip are some other rather obvious problems.
- **All except a select few**. But which "select few"? I don't know, maybe just filter out the above several, like Cookies? I tried a few things, and nothing seemed to work. I don't remember the exact errors.
- **None except a select few**. This is the most "unfaithful" proxy, but has the highest likelihood of actually working, because my hand-crafted request, which worked, has very few HTTP headers, no fancy gzip, and is all-round just Pretty Basic.

### Gotcha: Firefox `fetch` sends a weird Content-Type header

I came across lots of problems ([apparently empty request body](https://github.com/easoncxz/twitanalysis/wiki/journal-2020-09-10:-Getting-very-very-stuck-with-the-passthru-OAuth-proxy-idea), or [truncated response](https://github.com/easoncxz/twitanalysis/issues/7#issuecomment-691134174)), until at last I narrowed down to realise that somewhere along the line, somebody is unhappy about Firefox's `fetch` sending this header:

```
Content-Type: application/json;charset=utf-8
```

... instead of this one:

```
Content-Type: application/json
```

Come on! This isn't even reasonable. Both of these should work just fine.

But anyway, I managed to narrow it down to this only because at some point I was looking at a `curl` POST request **working** from the terminal, while (what I thought was) an equivalent `fetch` request was **NOT working** from the Firefox dev console. It was basically a game of Spot-the-difference.

## Dimension 2: HTTP request body

[`doUpstreamRequest`](https://hackage.haskell.org/package/http-proxy-0.1.1.0/docs/src/Network.HTTP.Proxy.html#doUpstreamRequest) from [`http-proxy`](https://hackage.haskell.org/package/http-proxy-0.1.1.0) has a fancy implementation: Conduit is used, and some streaming stuff is set up between the two request bodies, and the two response bodies.

I am not smart, and I don't know Conduit, so with the aim of simplifying the implementation and "just getting it to work", I decided to consider passing around entirely in-memory lazy ByteStrings as acceptable. --- however this still didn't make things simple enough for me, because both `Wai` and `HC` force me to handle some chunked request bodies:

- Wai exposes only this for reading the request body: [`getRequestBodyChunk :: Request -> IO ByteString`](https://www.stackage.org/haddock/lts-16.12/wai-3.2.2.1/Network-Wai.html#v:getRequestBodyChunk)
- `HC.Request` has a **sum type** [`data RequestBody`](https://www.stackage.org/haddock/nightly-2020-09-16/http-client-0.6.4.1/Network-HTTP-Client.html#t:RequestBody), which makes it easy to assign to an `HC.Request { HC.requestBody = ... }`, but just about impossible to inspect the body of the `HC.Request` before asking the `HC` library to send the request off. Debugging became very difficult.

In the end, I had to write some chunk-buffering function to collect all chunks into one big in-memory lazy ByteString, and also had to do the debug-printing **before** component values (such as the list of HTTP headers, the lazy-ByteString request body, and the URL) to into forming a `HC.Request` value.

### Gotcha: [`Scotty.request :: ActionM Wai.Request`](https://www.stackage.org/haddock/lts-16.12/scotty-0.11.6/Web-Scotty.html#v:request) has an empty body!

It turns out this might be the reason why I'm getting those "Missing required parameter: status." errors --- it certainly doesn't help if my backend server can't read the HTTP request body that my frontend app sent!

The solution was somehow using Scotty's [`body :: ActionM BSL.ByteString`](https://www.stackage.org/haddock/lts-16.12/scotty-0.11.6/Web-Scotty.html#v:body). It rather straightforwardly gave me the entire lazy ByteString, and I basically had no problems since.

In the end, I didn't set any explicit `Content-Length` on requests made by either my browser frontend or my Haskell backend, but I did have to explicitly set `Content-Type` from my browser frontend, because of that weird `;charset=utf-8` issue.

# Related links

The above was all I could piece together after-the-fact. The following are some links opened in my browser while working on this:

- MDN: [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) -- a guide
  - MDN: [Using Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch#Headers) -- another guide
  - MDN: [Body.json()](https://developer.mozilla.org/en-US/docs/Web/API/Body/json) -- note: **it returns a Promise**! This tripped me up a long time and I was wondering why I'm getting empty responses but with HTTP 200 OK in my browser.
  - MDN: [fetch()](https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/fetch) -- the reference
- Some Haskell library references:
  - [`Network.OAuth`](https://www.stackage.org/haddock/lts-16.12/oauthenticated-0.2.1.0/Network-OAuth.html) -- from the [`oauthenticated`](https://www.stackage.org/lts-16.12/package/oauthenticated-0.2.1.0) library for performing OAuth authorisation flow and request signing.
  - [`Network.Wai`](https://www.stackage.org/haddock/lts-16.12/wai-3.2.2.1/Network-Wai.html) -- Wai modules
  - [`Network.HTTP.Client`](https://www.stackage.org/haddock/nightly-2020-09-16/http-client-0.6.4.1/Network-HTTP-Client.html) --- HC modules
  - [`Web.Scotty`](https://www.stackage.org/haddock/lts-16.12/scotty-0.11.6/Web-Scotty.html) -- Usual Scotty stuff
  - The [`doUpstreamRequest`](https://hackage.haskell.org/package/http-proxy-0.1.1.0/docs/src/Network.HTTP.Proxy.html#doUpstreamRequest) function, as a reference point for my implementation.
    - The [`http-proxy`](https://hackage.haskell.org/package/http-proxy-0.1.1.0) package where this function came from.
- Some reading about cookie security:
  - OWASP [cheatsheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) on CSRF
  - [CSRF](https://guides.rubyonrails.org/security.html#cross-site-request-forgery-csrf) in the Rails guide on security
- Some randome internet article as a sanity-check on how to use `curl`: https://linuxize.com/post/curl-post-request/
- Twitter REST API reference:
  - One POST endpoint: [POST statuses/update](https://developer.twitter.com/en/docs/twitter-api/v1/tweets/post-and-engage/api-reference/post-statuses-update)
  - One GET endpoint: [GET account/verify_credentials](https://developer.twitter.com/en/docs/twitter-api/v1/accounts-and-users/manage-account-settings/api-reference/get-account-verify_credentials) --- pay attention to where in the sitemap this one is; for such a special endpoint, it is buried very, very deep in a benign-looking section.

And head over to https://twitter.com/ to relax for a while, and read about the 2020 doom of the day :)