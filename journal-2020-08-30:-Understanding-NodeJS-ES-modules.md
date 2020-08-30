# Consolidating the knowledge around experiments run yesterday

I made hardly any code contributions today, but I carefully read through the NodeJS documentation on its handling of ES modules. In particular, I read about how to run code written using ES modules, under various circumstances:

- Interactively over the `node` REPL
- Piped into STDIN of `node`
- Interpreted as a script via some `node my-script.js` command

Yesterday I was randomly reading a bunch of material, not understanding how everything fits together:

- unofficial blogposts counting the history of nodejs module system development: ([LogRocket](https://blog.logrocket.com/how-to-use-ecmascript-modules-with-node-js/))
- ideas about asking TypeScript to output `.mjs` files: ([Github issue](https://github.com/microsoft/TypeScript/issues/18442))

but today I read the NodeJS official documentation, for NodeJS v14:

- [Modules: ECMAScript modules](https://nodejs.org/docs/latest-v14.x/api/esm.html)

The outcome of reading this documentation is that the random fiddling that I made work yesterday actually makes sense now, and I kind of know what I'm doing. I'm also actually writing out the body of the wiki post for yesterday; see it again:

- [journal/2020-08-29: Making node, ts-node, and browser all work](https://github.com/easoncxz/twitanalysis/wiki/journal-2020-08-29:-Making-node,-ts-node,-and-browser-all-work)

# A bottleneck: `ts-node`

So actually I know how to get TypeScript and NodeJS all operating on ES modules:

- In `tsconfig.json`, use a high `target` (e.g. `es2015`, `es2020`, `esnext`), so that `module` is implied to be default at least `es2015`.
- In `package.json` use `"type": "module"` so that `ts-out/*.js` are interpreted by NodeJS as ES modules, not CommonJS modules.

However, the other workflow I want to support, instead of just compiling TypeScript source code and running the compilation output separately, is to use ts-node as an interpreter --- but ts-node isn't quite there yet:

- Bug report ticket: [`ts-node` fails when ES Modules are in the dependency graph in Node.js 13+](https://github.com/TypeStrong/ts-node/issues/935)
- Guidance ticket: [ESM support: soliciting feedback](https://github.com/TypeStrong/ts-node/issues/1007)

While I am more-or-less comfortable now about handling ES modules in TypeScript and NodeJS, including back-and-forth compatibility, I know hardly anything about ts-node --- and nothing works so far: not as a REPL, neither as an interpreter. Here's a dead-end branch:

- [`dead-ends/2020-08-30-ts-node-es-modules-errors`](https://github.com/easoncxz/twitanalysis/tree/dead-ends/2020-08-30-ts-node-es-modules-errors)