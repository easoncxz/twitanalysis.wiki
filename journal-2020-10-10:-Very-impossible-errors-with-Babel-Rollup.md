Regardless if I'm running them in stages or in fusion, I got lots of errors:

# Build-time errors: `yarn ru`

```
src/react-playground.js → static/initial-js-playground.js...
[!] (plugin commonjs) SyntaxError: Unexpected token (131:8) in /Users/eason/pg/twitanalysis/frontend-app/src/react-playground.js
src/react-playground.js (131:8)
129:     if (h === undefined) {
130:       return (
131:         <div>
             ^
132:           <p>(The clock is stopped.)</p>
133:           <button onClick={
SyntaxError: Unexpected token (131:8) in /Users/eason/pg/twitanalysis/frontend-app/src/react-playground.js
    at Object.pp$4.raise (/Users/eason/pg/twitanalysis/frontend-app/node_modules/rollup/dist/shared/rollup.js:15416:13)
    at Object.pp.unexpected (/Users/eason/pg/twitanalysis/frontend-app/node_modules/rollup/dist/shared/rollup.js:13108:8)
    at Object.pp$3.parseExprAtom (/Users/eason/pg/twitanalysis/frontend-app/node_modules/rollup/dist/shared/rollup.js:14815:10)
    at Object.pp$3.parseExprSubscripts (/Users/eason/pg/twitanalysis/frontend-app/node_modules/rollup/dist/shared/rollup.js:14618:19)
    at Object.pp$3.parseMaybeUnary (/Users/eason/pg/twitanalysis/frontend-app/node_modules/rollup/dist/shared/rollup.js:14595:17)
    at Object.parseMaybeUnary (/Users/eason/pg/twitanalysis/frontend-app/node_modules/rollup/dist/shared/rollup.js:19016:29)
    at Object.pp$3.parseExprOps (/Users/eason/pg/twitanalysis/frontend-app/node_modules/rollup/dist/shared/rollup.js:14530:19)
    at Object.pp$3.parseMaybeConditional (/Users/eason/pg/twitanalysis/frontend-app/node_modules/rollup/dist/shared/rollup.js:14513:19)
    at Object.pp$3.parseMaybeAssign (/Users/eason/pg/twitanalysis/frontend-app/node_modules/rollup/dist/shared/rollup.js:14481:19)
    at Object.pp$3.parseParenAndDistinguishExpression (/Users/eason/pg/twitanalysis/frontend-app/node_modules/rollup/dist/shared/rollup.js:14911:28)
```

```
src/react-playground.js → static/react-playground.js...
(!) Error when using sourcemap for reporting an error: Can't resolve original location of error.
src/react-playground.js: (145:152)
(!) Error when using sourcemap for reporting an error: Can't resolve original location of error.
src/react-playground.js: (151:152)
(!) Missing exports
https://rollupjs.org/guide/en/#error-name-is-not-exported-by-module
src/react-playground.js
createElement is not exported by node_modules/react/index.js
130:       return (
131:         <div>
132:           <p>(The clock is stopped.)</p>
               ^
133:           <button onClick={
134:             () => props.dispatch(props.actions.startClock())
```

```
src/react-playground.js → static/react-playground.js...
[!] Error: 'default' is not exported by node_modules/redux/es/redux.js, imported by src/react-playground.js
https://rollupjs.org/guide/en/#error-name-is-not-exported-by-module
src/react-playground.js (4:7)
2: import React from 'react';
3: import ReactDOM from 'react-dom';
4: import Redux from 'redux';
          ^
5:
6: //import ReduxThunk from 'redux-thunk';
Error: 'default' is not exported by node_modules/redux/es/redux.js, imported by src/react-playground.js
    at error (/Users/eason/pg/twitanalysis/frontend-app/node_modules/rollup/dist/shared/rollup.js:5212:30)
    at Module.error (/Users/eason/pg/twitanalysis/frontend-app/node_modules/rollup/dist/shared/rollup.js:9715:16)
    at handleMissingExport (/Users/eason/pg/twitanalysis/frontend-app/node_modules/rollup/dist/shared/rollup.js:9637:28)
    at Module.traceVariable (/Users/eason/pg/twitanalysis/frontend-app/node_modules/rollup/dist/shared/rollup.js:10110:24)
    at ModuleScope.findVariable (/Users/eason/pg/twitanalysis/frontend-app/node_modules/rollup/dist/shared/rollup.js:8669:39)
    at MemberExpression.bind (/Users/eason/pg/twitanalysis/frontend-app/node_modules/rollup/dist/shared/rollup.js:6385:49)
    at CallExpression$1.bind (/Users/eason/pg/twitanalysis/frontend-app/node_modules/rollup/dist/shared/rollup.js:2845:23)
    at CallExpression$1.bind (/Users/eason/pg/twitanalysis/frontend-app/node_modules/rollup/dist/shared/rollup.js:6578:15)
    at VariableDeclarator.bind (/Users/eason/pg/twitanalysis/frontend-app/node_modules/rollup/dist/shared/rollup.js:2845:23)
    at VariableDeclaration.bind (/Users/eason/pg/twitanalysis/frontend-app/node_modules/rollup/dist/shared/rollup.js:2841:31)
```

# Run-time errors: inside the browser console

```
Uncaught ReferenceError: require is not defined
    <anonymous> http://localhost:5000/react-playground.js:201
    <anonymous> http://localhost:5000/react-playground.js:14572
```

```
  /** @license React v16.13.1
   * react.production.min.js
   *
   * Copyright (c) Facebook, Inc. and its affiliates.
   *
   * This source code is licensed under the MIT license found in the
   * LICENSE file in the root directory of this source tree.
   */

  var l = require("object-assign"),
      n = "function" === typeof Symbol && Symbol["for"],
      p = n ? Symbol["for"]("react.element") : 60103,
      q = n ? Symbol["for"]("react.portal") : 60106,
      r = n ? Symbol["for"]("react.fragment") : 60107,
      t = n ? Symbol["for"]("react.strict_mode") : 60108,
      u = n ? Symbol["for"]("react.profiler") : 60114,
      v = n ? Symbol["for"]("react.provider") : 60109,
      w = n ? Symbol["for"]("react.context") : 60110,
      x = n ? Symbol["for"]("react.forward_ref") : 60112,
      y = n ? Symbol["for"]("react.suspense") : 60113,
      z = n ? Symbol["for"]("react.memo") : 60115,
      A = n ? Symbol["for"]("react.lazy") : 60116,
      B = "function" === typeof Symbol && Symbol.iterator;
```

Related reading:

- Ordeing of Rollup plugins: https://github.com/rollup/rollup/issues/1743#issuecomment-349432759
- More ordering of plugins: https://github.com/rollup/rollup-plugin-commonjs/issues/239#issuecomment-419788722

And if [`commonjs({ transformMixedEsModules: true })`](https://www.npmjs.com/package/@rollup/plugin-commonjs#transformmixedesmodules):

```
Uncaught ReferenceError: exports is not defined
    <anonymous> http://localhost:5000/react-playground.js:2182
    <anonymous> http://localhost:5000/react-playground.js:2210
    <anonymous> http://localhost:5000/react-playground.js:10117
```

Related:

- `exports` not defined: https://github.com/rollup/rollup-plugin-commonjs/issues/399
- Input somehow contained `Object.defineProperty(exports, "__esModule", { value: true })`? https://github.com/rollup/rollup/issues/2332

# Solution

I think the big idea that I may have missed, was that since I should **write configurations that express exactly what I mean**.

I never intended to use Babel for more than transforming the JSX syntax, so I should use only `@babel/preset-react`, instead of also `@babel/preset-env`. That way, the Babel-output is a lot cleaner (i.e. doesn't have a bunch of stuff like `_interopRequireDefault`, `_interopRequireWildcard`, `_inherits`, `_objectSpread`), and preserves its apparent module-system type (CommonJS or ESModule).

# Bonus

Looks like I got jspm importmap-shim working, and so now I have this half-bundle where I bundle only my application code, but use external libraries through jspm CDN:

```html
    <script type="module" src="https://jspm.dev/es-module-shims"></script>
    <script type="importmap-shim">
      {
        "imports": {
          "react": "https://jspm.dev/react@16",
          "react-dom": "https://jspm.dev/react-dom@16",
          "redux": "https://jspm.dev/redux@4",
          "redux-thunk": "https://jspm.dev/redux-thunk@2"
        }
      }
    </script>
```

```html
    <div id="root"></div>

    <script type="module-shim" src="./react-playground.js"></script>
  </body>
```

```javascript
// static/react-playground.js

import RRR from 'react';
import ReactDOM from 'react-dom';
import { createStore } from 'redux';
```

![image](https://user-images.githubusercontent.com/1837369/95647232-4c34e900-0b2a-11eb-8060-b008d1d238a6.png)

You can see the browser firing off a lot of requests to jspm, after loading up my application bundle:

![image](https://user-images.githubusercontent.com/1837369/95647242-68388a80-0b2a-11eb-8750-3bdbf17abb2b.png)
