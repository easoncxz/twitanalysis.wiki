First, some house-keeping: modules are shuffled around to be in a nice namespaced tree shape.

```
% tree src
src
├── Network
│   └── OAuth
│       └── ThreeLegged
│           └── Patched.hs
├── TwitAnalysis
│   ├── AppEnv.hs
│   ├── ButlerDemo.hs
│   ├── MiscWaiMiddleware.hs
│   ├── OAuth
│   │   └── AuthFlow.hs
│   ├── ScottyApp.hs
│   └── Utils.hs
└── Web
    └── Scotty
        └── Session.hs

7 directories, 8 files
```

# The problem of `AppEnv`

I am having serious issues with the module design for `AppEnv` --- this module wants to import basically every other module, and every module wants to import this module too. Circular-imports **everywhere**!!

For the moment I don't know how this was supposed to be worked around; I *must* be missing something here.

# The SOLUTION of `AppEnv`: just nest them!

I took inspiration from when I was writing Elm update functions and models. Models can be composed out of smaller models, messsage-types can be composed out of smaller message-type. Small views only needed to care about the "small models" and "small message-types".

Here, `Env` types can be composed out of smaller `Env` types that come from various modules. Since there is a small-to-large ordering, there are no cycles. Neat!

# OAuth with cookie-sessions

This is a big achievement. Basically closed issue [#6](https://github.com/easoncxz/twitanalysis/issues/6).

Things were definitely made easier as I started to grasp how to work with multiple modules and multiple `Env` types -- now, I have one module actually importing and depending on the `Env` type of another module. No problem at all -- the dependency structure for these `Env` usages are not different from ordinary function usages at all, so everything just works as normal. Nothing weird.

I also realised that it sometimes make sense to let `view` functions demand more parameters, like this:

```haskell
-- src/TwitAnalysis/LoginFlow.hs

-- | Parameterise over where to redirect to if the user is not yet logged-on
viewHome :: String -> Env -> ActionM ()
viewHome loginPath env = ...

-- | Ask to use the Env of another module (!!), and also parameterise over
-- where to redirect to when login succeeds.
viewLogin :: Env -> Auth.Env -> String -> Scotty.ActionM ()
viewLogin env authEnv homePagePath = ...
```

So as of today, I finally can let the end-user refresh the page and still have access to the access tokens!

![image](https://user-images.githubusercontent.com/1837369/92309348-e3bd8e00-eff8-11ea-9870-2fd1c8769655.png)

Look in the networks panel, and you can see that I've refreshed the page several times, without hitting the `/login` endpoint again, and yet the page is still able to show me my tokens!

# Next steps

There are several parallel choices:

- Make a pass-through endpoint to Twitter's API.
- Set up some SSL tooling for local development use, since cookies need to be `Secure`.

Probably pass-through endpoint. That sounds exciting.