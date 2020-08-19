Not sure why I got myself into fiddling with ESLint… I thought it would be easy. Boy, was I wrong…

Reading list:

- Mixing JavaScript and TypeScript in one project? Check out this comment: https://github.com/typescript-eslint/typescript-eslint/issues/109#issuecomment-536160947
- Careful not to mix your JS and TS configurations! https://github.com/typescript-eslint/typescript-eslint/issues/792#issuecomment-517762395

Right, of course: I went into setting up ESLint because my Vim LSP tooling (`coc.nvim` / [`coc-eslint`](https://github.com/neoclide/coc-eslint)) is printing errors about ESLint not found. "Ok, I'll silence it…"

- Vim + LSP setup, for JavaScript: (a blog article) https://www.kieranbamforth.me/post/vim-lsp
  - After which I found this big aggregation site: https://langserver.org/
    - Which suggests this npm package for a JavaScript LSP server: https://www.npmjs.com/package/javascript-typescript-langserver
      - Which doesn't say how to run it in stdio mode, except there being this suggestive source file: https://github.com/sourcegraph/javascript-typescript-langserver/blob/master/src/language-server-stdio.ts
        - Which, to be fair, had I known about the [`"bin"`](https://github.com/sourcegraph/javascript-typescript-langserver/blob/master/package.json#L94) field in `package.json`, I could find out.

I had to silence some recommended warnings about [`no-unused-vars`](https://eslint.org/docs/rules/no-unused-vars#varsignorepattern). I couldn't figure out how the docs mapped to the config file. Turns out, when docs that say...

```javascript
/*eslint no-unused-vars: ["error", { "varsIgnorePattern": "[iI]gnored" }]*/

var firstVarIgnored = 1;
var secondVar = 2;
console.log(secondVar);
```

... that means your `.eslint.js` file should say:

```javascript
module.exports = {
  "rules": {
    "no-unused-vars": [ "error", { "varsIgnorePattern": "[iI]gnored" } ]
  }
};
```

If only ESLint could put this simple piece of documentation somewhere. I looked for this while I was working for my job as well, and I couldn't find it.

# Managing dependencies via jspm

jspm seems simply enough, but I still need a way to import/export things. Turns out, according to [issue 2726 from TypeScript official](https://github.com/microsoft/TypeScript/issues/2726), the ES2015 module syntax for re-exporting the default-export is like this:

```javascript
export { default } from "module2"
```

That means I can curate some kind of `dependencies.js` module, where I have a bunch of re-exports like this:

```javascript
export { default as React } from "https://jspm.dev/react@16";
export { default as ReactDOM } from "https://jspm.dev/react-dom@16";
```

Easy!