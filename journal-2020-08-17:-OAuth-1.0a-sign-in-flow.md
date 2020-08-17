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

At least this is what seems to work. It is nonetheless curious that the Twitter docs are a bit conflicted.

For the request token endpoint, see the [reference page](https://developer.twitter.com/en/docs/authentication/api-reference/request_token) suggesting headers:

![image](https://user-images.githubusercontent.com/1837369/90392654-67afe480-e0e3-11ea-96ff-2fdf3e61bda7.png)

... and yet the [guide](https://developer.twitter.com/en/docs/authentication/oauth-1-0a/obtaining-user-access-tokens) is unclear whether they are headers or query-params:

![image](https://user-images.githubusercontent.com/1837369/90392965-f91f5680-e0e3-11ea-93cb-23dca7c13ddb.png)

In the end, it is the query-string params that worked for the request token endpoint. When I use HTTP headers, I keep getting errors (in XML-format HTTP responses) saying my callback URL isn't registered, thought it clearly already is. I even tried non-localhost domain names and port 80; same error, unless I use query-string params.