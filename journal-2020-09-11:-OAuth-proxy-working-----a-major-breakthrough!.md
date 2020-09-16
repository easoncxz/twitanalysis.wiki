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
- an possibly-empty HTTP request body in the request made to Twitter APIs (as per [yesterday's journal](https://github.com/easoncxz/twitanalysis/wiki/journal-2020-09-10:-Getting-very-very-stuck-with-the-passthru-OAuth-proxy-idea)), or
- just outright "Authorization error" from Twitter's API responses, an indication that perhaps the request body that formed part of the OAuth request-signing signature base string isn't the same request body that is actually sent over the wire.

There basically seems to be issues with how the HTTP request/response bodies are threaded around.

On the other hand, my single-purpose hand-crafted `HC.Request` for sending a tweet via the [POST statuses/update](https://developer.twitter.com/en/docs/twitter-api/v1/tweets/post-and-engage/api-reference/post-statuses-update) Twitter API endpoint seems to be working fine, and I've sent quite a few tweets that way already:

- https://github.com/easoncxz/twitanalysis/issues/7#issuecomment-688841415

The contrast between the one working case and the other not-working case brews this idea:

- What if instead of trying to do a systematic replica of the HTTP request coming from the TwitAnalysis frontend and send that to the Twitter API, I just pick out a small number of known-relavant bits of the `Wai.Request` coming from my TwitAnalysis frontend, like the request method, path, Content-Type, and request body?

Surely Twitter cannot know whether my `HC.Request` is hand-crafted or pieced together using bits from a `Wai.Request`? That is the main idea. (Spoiler: in the end, this idea worked, though not without weird unexplained quirks.)

# `Content-Length` seems to matter a lot

# Gotcha: `Scotty.request :: Wai.Request` has an empty body!

# Gotcha: `fetch` sends weird `Content-Type` header