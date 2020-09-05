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

I am having serious issues with the module design for `AppEnv` --- this module wants to import basically every other module, and every module wants to import this module too. Circular-imports **everywhere**!!

For the moment I don't know how this was supposed to be worked around; I *must* be missing something here.