Hardly any code contributions today, but I carefully read through the nodejs documentation on the handling of ES modules in nodejs. In particular, just how to run code written with ES modules under various circumstances:

- Interactively over the `node` REPL
- Piped into STDIN of `node`
- Interpreted as a script via some `node my-script.js` command

The documentation page is this one, for NodeJS v14:

- [Modules: ECMAScript modules](https://nodejs.org/docs/latest-v14.x/api/esm.html)

The outcome of reading this documentation is that the random fiddling that I made work yesterday actually makes sense now, and I kind of know what I'm doing. I'm also actually writing out the body of the wiki post for yesterday; see it again:

- [journal/2020-08-29: Making node, ts-node, and browser all work](https://github.com/easoncxz/twitanalysis/wiki/journal-2020-08-29:-Making-node,-ts-node,-and-browser-all-work)