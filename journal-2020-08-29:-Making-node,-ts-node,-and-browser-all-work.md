This is a long post to be written, so this is just a placeholder for now. See the commit message in this commit for a taster:

- [Set up unified build processes: browser, nodejs](https://github.com/easoncxz/twitanalysis/commit/5e0656b0126e278cd9d6732c5361e59ccd9c9c36)

Topics overview:

- npm, yarn 1, yarn 2
- TypeScript output module format
- TypeScript `baseUrl`/`paths` situation
- nodejs `"type": "module"` option in `package.json`, and various `.{js,cjs,mjs}` shenanigans.

# Yarn versions: "classic" Yarn 1 and "berry" Yarn 2

Yarn 1, aka Yarn "Classic", has its documentation hosted at [classic.yarnpkg.com](https://classic.yarnpkg.com/lang/en/). Yarn 2, which seems to be just referred to as "Yarn", is hosted on the unqualified domain [yarnpkg.com](https://yarnpkg.com/).

Since the [installation guide from yarnpkg.com](https://yarnpkg.com/getting-started/install) tells me to install the "berry" version, I tried it out:

```
$ cd twitanalysis/frontend-app/
$ yarn set version berry
$ yarn --version
2.1.1
```

Yarn 2 is certainly weird; this "Plug'n'Play" (aka "PnP") convention is a whole different situation. While PnP seems much more careful, sensible, and explicit about the dependencies of each package, it is a big change. To give you an idea of how disruptive of an upgrade it is, Yarn 2 doesn't produce a `node_modules/` directory at all after you run `yarn install`. As such, I came across a pile of issues with TypeScript, since the `node_modules/@types/foobar` type declarations can't be found:

- https://github.com/arcanis/pnp-webpack-plugin/issues/14
- https://github.com/yarnpkg/berry/issues/1483

The [migration guide](https://yarnpkg.com/advanced/migration) for migrating from Yarn 1 to Yarn 2 is also very long. I decided to stick with Yarn Classic for now:

```
$ yarn --version
2.1.1     (or something; this global-Yarn version doesn't really matter)
$ cd twitanalysis/frontend-app/
$ yarn set version latest
 ... downloading into `.yarn/releases/xxx.js` ...
$ yarn --version
1.22.5    (the global `yarn` executable loaded up the project-local Yarn CLI copy inside `.yarn/releases`)
```

