# Fiddling with tooling

I went into setting up ESLint because my Vim LSP tooling (`coc.nvim` / [`coc-eslint`](https://github.com/neoclide/coc-eslint)) is printing errors about ESLint not found. I wanted to silence this error message properly: by installing and configuring ESLint. I thought it would be easy, if I just went for something simple. Boy, was I wrong…

Reading list:

- Mixing JavaScript and TypeScript in one project? Check out this comment: https://github.com/typescript-eslint/typescript-eslint/issues/109#issuecomment-536160947
- Careful not to mix your JS and TS configurations! https://github.com/typescript-eslint/typescript-eslint/issues/792#issuecomment-517762395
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

If only ESLint could put an example like this somewhere to explain the "doc - config" mapping.

Since I'm used to Haskell's "leading underscore" convention, I'm replicating it here:

```javascript
{ "no-unused-vars": [ "error", {
    "varsIgnorePattern": "^_",
    "argsIgnorePattern": "^_",
}]}
```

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

# Trying out React

I'm not trying to understand anything about React, just trying to get it to run. There seems to be a worked example just like that:

- Official React docs: https://reactjs.org/docs/add-react-to-a-website.html#add-react-in-one-minute
  - Which links to this full example source via Gist: https://gist.github.com/gaearon/6668a1f6986742109c00a581ce704605

Sure enough, by adapting it to my dependency situation naturally, things did just work. I even added some dynamic loading/reloading of the React component.

Initially, the page looks like this:

![image](https://user-images.githubusercontent.com/1837369/90644741-34a75580-e289-11ea-9c1e-3b5a782ea3b5.png)

After I click "Load React component!", which is a button outside of React:

![image](https://user-images.githubusercontent.com/1837369/90645716-679e1900-e28a-11ea-849c-4a3ee08d32d8.png)

Sure enough, stuff from React got rendered out. Now if I click the React-managed "Like" button:

![image](https://user-images.githubusercontent.com/1837369/90645827-89979b80-e28a-11ea-994d-61e52163034e.png)

Again, sure enough, stuff happened as per code written in a React "component" of some sort.

Because I Google'd around a bit and found `ReactDOM.unmountComponentAtNode(elem)` API, and it does what I want: when I click "Load React componenet!" again, it's as if the React component is showing up for the first time --- the "Like" button, instead of the "You liked this!" text label, is shown once again.

This is all pretty good. I consider myself "on my way" with React.