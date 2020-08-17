# OAuth 1.0a sign-in flow

Basically, follow the Twitter docs and you'll be good.

Guide:

- https://developer.twitter.com/en/docs/authentication/oauth-1-0a/obtaining-user-access-tokens

Reference:

- Request token endpoint: https://developer.twitter.com/content/developer-twitter/en/docs/basics/authentication/api-reference/request_token
- Authorisation endpoint: https://developer.twitter.com/content/developer-twitter/en/docs/basics/authentication/api-reference/authorize
- Access token endpoint: https://developer.twitter.com/content/developer-twitter/en/docs/basics/authentication/api-reference/access_token

# Gotchas

The main gotcha is that, in the Haskell library [`oauthenticated`][lib], there's this type `Server` which seems to encourage using the same server configuration throughout all three endpoints:

```haskell
data Server =
  Server { parameterMethod :: ParameterMethod
         , signatureMethod :: SignatureMethod
         , oAuthVersion    :: Version
         } deriving ( ... )

data ParameterMethod = AuthorizationHeader
                     | RequestEntityBody
                     | QueryString
                       deriving ( ... )

data SignatureMethod = HmacSha1
                     | Plaintext
                     deriving ( ... )

```

[lib]: https://www.stackage.org/lts-16.10/package/oauthenticated-0.2.1.0

However that's not what we want.

- For the request token endpoint, we want `parameterMethod = QueryString`.
- For the access token endpoint, we want `parameterMethod = AuthorizationHeader`.

At least this is what seems to work. It is nonetheless curious that the Twitter docs are a bit conflicted. For the request token endpoint, see the reference page suggesting headers:

