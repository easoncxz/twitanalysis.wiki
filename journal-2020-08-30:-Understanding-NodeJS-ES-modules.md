Hardly any code contributions today, but I carefully read through the nodejs documentation on the handling of ES modules in nodejs. In particular, just how to run code written with ES modules under various circumstances:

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