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

# TypeScript output format: module format, and more

TypeScript is a bit weird --- or perhaps rather, JavaScript is a bit weird --- there seems to be more than one dimension to the question of "which version of the language are you using?", because **module systems**. Basically, the big split is between CommonJS modules (aka "CJS"/"cjs") and ES2015 modules (aka "ES6 modules", aka "ES modules", aka "ESM"). TypeScript seems capable of specifying which `target` ECMAScript version to compile to, **separately from** the module system in which to format output modules in the output directory tree. Look at these two very similarly-sounding `tsconfig` options:

- [`module: CommonJS | ES2015 | AMD | UMD | System | ...`](https://www.typescriptlang.org/tsconfig#module) --- this is about the module format to use in TypeScript's compilation output, e.g. whether to output `import { foobar } from './my-module';`.
- [`target: ES3 | ES5 | ES6 | ES2015 | ES2016 | ...`](https://www.typescriptlang.org/tsconfig#target) --- this is about what ECMAScript language features are ok to be used in TypeScript's compilation output, e.g. arrow-functions, async-iterators etc.
- [`lib: (array of) ES5 | ES2015 | DOM | WebWorker | ...`](https://www.typescriptlang.org/tsconfig#lib) --- this is about what built-in library APIs to ok to be used in TypeScript's compilation output, e.g. `Math`, `Map`, or DOM types.

These three options are very similar-looking, and indeed they are not fully independent. `target` determines the default for `lib` and `module` (I guess that makes sense). We will come back to this topic in the section below about NodeJS's supported module formats.

# TypeScript `baseUrl` and `paths`

This is also sometimes referred to as the `tsconfig-paths` problem. The problem and solutions are centered around one situation: within the source-code tree of your app or library, how should your modules refer to each other in the `import` lines? By default, you'll have to use relative-imports, which may potentially involve a lot of "double-dots", like this:

```javascript
import { foo, bar } from '../../../src/nested/module-two/oh-how-deep';

function fooTwice(something) {
  foo(something);
  foo(something);
}
```

That may be undesirable because it's hard to follow by-eye. TypeScript provides the [`baseUrl`](https://www.typescriptlang.org/tsconfig#baseUrl) tsconfig option to allow imports that look like global imports:

```javascript
// tsconfig.json
{
  "compilerOptions": {
    "baseUrl": "./"  // relative to `tsconfig.json`
  }
}
```

and then you can drop all the double-dots and start `src` with implied path:

```javascript
import { foo, bar } from 'src/nested/module-two/oh-how-deep';  // Wow, no double-dots!!

function fooTwice(something) {
  foo(something);
  foo(something);
}
```

The [`paths`](https://www.typescriptlang.org/tsconfig#paths) option provides some more sugar on top of that: it allows you to add a layer of indirection between what you write in your `.ts` source code and how the TypeScript compiler interprets it for finding dependent modules for more compilation. Like this:

```javascript
// tsconfig.json
{
  "compilerOptions": {
    "baseUrl": "./",  // relative to `tsconfig.json`
    "paths": {
      "my-foobar-lib/*": ["src/*"]  // relative to `baseUrl`; exact pattern syntax is unclear
    }
  }
}
```

and correspondingly in the import site:

```javascript
import { foo, bar } from 'my-foobar-lib/nested/module-two/oh-how-deep';  // Wow, a nonsense module path!

function fooTwice(something) {
  foo(something);
  foo(something);
}
```

Unfortunately, for some reason unknown to me, the TypeScript compilation process doesn't actually do anything about these import lines with these special interpretation rules. `tsc` would just **interpret** the `import` lines according to `baseUrl` and `paths` from `tsconfig.json` for the sake of looking up source files for compilation, but will output the `import { foo, bar } from 'foobar-lib/whatever';` line as-is, namely with the `foobar-lib/` prefix intact.

Perhaps it may be useful to somehow "connect up" with the execution environment of the output JavaScript, but for now, if I do use either or both of `baseUrl` and `paths`, then when I run `node ts-out/main.js`, `ts-out/main.js` will still try to import `src/whatever` --- which obviously may not exist, because originally the `whatever` module might even be in TypeScript, not JavaScript which NodeJS could understand.

It is possible to use a workaround library, like the apparently very popular [`tsconfig-paths` npm package](https://www.npmjs.com/package/tsconfig-paths), but that would add a runtime dependency in the environment **after** TypeScript compilation has taken place. Plus it adds another moving part. I don't like that. Just to throw in one more problem --- [`ts-node`](https://github.com/TypeStrong/ts-node), which I find quite useful in inspecting my code in a REPL during development, appears to have issues with tsconfig `paths` option:

- https://github.com/TypeStrong/ts-node/issues/138

In the next section we'll also see some ways in which `baseUrl` and `paths` interplays with NodeJS tooling.

# ES modules on nodejs

In some ways, the browsers are ahead of nodejs in terms of module loading: ES modules Just Work on Firefox now, and yet there are still lots of "experimental" stuff and weird backwards-compatibility roundabouts. I guess it isn't easy to change things when there's a huge ecosystem you need to support as the same party.

It turns out that this NodeJS documentation page nicely and exactly explains all of what I'm wondering about:

- [Modules: ECMAScript modules](https://nodejs.org/docs/latest-v14.x/api/esm.html)

The TL;DR is:

- Use `"type": "module" | "commonjs"` in `package.json` to change the way nodejs handles `.js` source files.
- Use `.cjs` or `.mjs` extensions to always demand certain modules be handled in certain ways.

It seems like as of NodeJS v14, ES modules are supported everywhere except:

- In the REPL (argh, exactly where I wanted it the most), and
- In `.js` files if your `package.json` doesn't have `"type": "module"`.

To import ES modules from within a CommonJS module, you need to:

- use the ES `import()` expression to do a dynamic async import, (yes, nodejs makes this ES2015 construct available in CommonJS modules) and
- pass a string ending in `.mjs` as the _import specifier string_.
- The imported module is always an object, with possibly a key named `default`.

To import CommonJS modules from within an ES module, you need to:

- always import the entire CommonJS module as an "ES module default import", and
- pass a string ending in `.cjs` as the _import specifier string_.