Basically, as per my issue comment [last time]( https://github.com/easoncxz/twitanalysis/issues/5#issuecomment-687132271 ), I decided to vendor (i.e. straight-up copy-paste --- with copyright notice of course) the one lone module from the [`scotty-session`](http://hackage.haskell.org/package/scotty-session-0.0.5/docs/Web-Scotty-Session.html) package.

Once I got the vendored module to compile, I pieced together something that can remember who the user is. It provides the groundwork for handling authentication after OAuth authorisation succeeds.

# Architecture

I define an HTTP route layout like this:

- `GET /butler`: renders a form or a greeting, conditional upon whether we recognised the user from a session identified by a cookie from the HTTP request.
- `POST /butler/register`: handles a submission, mutates session state, then redirects back to `GET /butler`.
- `POST /butler/goodbye`: similar as `/register`, but erases instead of puts. Probably can be merged into one endpoint as `/register`.

# Screenshots!

First, a blank page is shown. Notice also the `Set-Cookie` response header, in the bottom-right:

![image](https://user-images.githubusercontent.com/1837369/92242858-90720f80-ef14-11ea-94ec-b6189b047a15.png)

After I type in a name and hit the submit button, I get redirected back to the same page I was at, but now it shows my name:

![image](https://user-images.githubusercontent.com/1837369/92243023-dd55e600-ef14-11ea-8407-eaff65891186.png)

If I click over to the "Request" tab in the bottom-right, I can see the form data submitted to my `POST /butler/register` endpoint, in `Content-Type: application/x-www-form-urlencoded` format.

![image](https://user-images.githubusercontent.com/1837369/92243144-18581980-ef15-11ea-95aa-e9f70f04cee5.png)

If I then click "Please forget about me", I can see my browser making a dip into `POST /butler/goodbye`, and then I get redirected back to the page with the form:

![image](https://user-images.githubusercontent.com/1837369/92243271-56edd400-ef15-11ea-8c9e-dc077abd82a5.png)

Success!

# Analysis

### Cookie lifetime

The cookie was never cleared. Even after "Please forget about me", it is merely the server-side state that was erased; the client-side session-id cookie is intact.

### Session lifetime

Because the session storage is just a `TVar (Map SomeSessionKey MySessionType)`, every time the server starts up, the "session storage" is effectively re-initialised.

However, the session storage is currently never proactively cleared --- only on some kind of `/logout` action, would the server delete the data identified by a session cookie.

### Cookie security (or the lack thereof)

The cookie isn't marked `Secure`. I haven't got any handy `https://localhost:6000` etc. TLS gateway set up yet, so I'll add that later, in my vendored `Web.Scotty.Session` module.

It is of course not safe to use the cookie-based sessions as-is for a real deploy --- any router between my user and my server would be able to session-highjack my authenticated user.

### Thread-safety

Because the session storage is based on the magnificent STM `TVar`, thread safety is guaranteed for-free. Woo-hoo, go Haskell! Multiple concurrent requests trying to step over each other will still each do their thing [atomically](https://www.stackage.org/haddock/lts-16.12/stm-2.5.0.0/Control-Monad-STM.html#v:atomically) (pun intended).

# Next step

Piece together OAuth and sessions, for an end-to-end authentication and authorisation solution.

- Issue filed: https://github.com/easoncxz/twitanalysis/issues/6