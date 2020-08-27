Since I don't like local state, Redux seems like a handy tool to isolate state and effects. I tried it out, and things more or less work.

# Tooling setup

I'm using Unpkg's global-variable-from-a-script-tag approach, as suggested by React docs ("[Getting Started § Online playgrounds](https://reactjs.org/docs/getting-started.html#online-playgrounds)"):

> If you prefer to use your own text editor, you can also [download this HTML file](https://raw.githubusercontent.com/reactjs/reactjs.org/master/static/html/single-file-example.html), edit it, and open it from the local filesystem in your browser.

I'm therefore working with just two static files:

- `frontend-app/react-playground.html`
- `frontend-app/react-playground.js`

The development workflow is:

```
$ cd frontend-app/
$ python3 -m http.server 5000
```

Then visiting <http://localhost:5000/react-playground.html>.

There were a few gotchas:

- jspm and unpkg are not the same:
    - jspm encourages ES2015 modules, and `<script type="importmaps">`, while
    - unpkg unifies each npm package as a script-tag flavoured global variable.
    - `@babel/standalone` is not able to transpile source code written using ES6 modules, so jspm is a no-deal here, since I want to use Babel to allow myself to write some nice JSX syntax.

# Philosophy

I come from Elm, so I'm used to a single global model/state/store, with all "components" being stateless. I think if I just pass the `dispatch` function into event-handlers inside my view/JSX definitions, then information will be able to "travel back to my Redux store from a distance". Then I'll just render the whole React root on each Redux store update, via Redux's `store.subscribe` API.

# Reading list

- React: a hint that a top-level call to `ReactDOM.render` on the root element would be fine:
    - [Main concepts > Rendering elements](https://reactjs.org/docs/rendering-elements.html)
- Redux: I probably survived by reading just these pages:
    - [Introduction > Getting started](https://redux.js.org/introduction/getting-started): basically covering the Store API.
    - [Introduction > Core concepts](https://redux.js.org/introduction/core-concepts): basically some jargon about "Actions" and "Reducers".
    - [Introduction > Three Principles](https://redux.js.org/introduction/three-principles): getting a sense of to what extent Redux is trying to be pure and good.

There is a big gotcha though: Redux is marketing everything as "pure", but didn't actually specify where to perform effects. They very haphazardly tacked on this concept of "middlewares", and somehow this [`redux-thunk`](https://github.com/gaearon/redux-thunk) 3rd-party library was listed as the first-step/number-one go-to for performing effects. This inappropriately-named page basically is how to do effects:

- [Advanced Tutorial > Async Actions](https://redux.js.org/advanced/async-actions): actually talks about how to perform effects

Like, what? You can't just advocate people to write side-effect-free code, and not provide a solution for performing effects front-and-centre. Ok, I suppose they also have these pages:

- [Tutorials > Redux Essentials > Async Logic and Data Fetching](https://redux.js.org/tutorials/essentials/part-5-async-logic)
- [Introduction > Learning Resources > Side Effects - Basics](https://redux.js.org/introduction/learning-resources#side-effects---basics)

# Comparison with Elm

The main difference is the signature of the update/reducer function:

```elm
-- Elm
update : msg -> model -> (model, Cmd msg)

-- Redux
reducer : action -> state -> state
```

Elm docs for the update function signature, for reference:

- [`Browser.element`](https://package.elm-lang.org/packages/elm/browser/1.0.2/Browser#element)

Notice that Redux emphasises that reducers should be pure functions, and should not perform any effects. Ok, well that means effects just have to be performed somewhere else.

# Results

I bumped into many issues, e.g.:

```
Warning: Render methods should be a pure function of props and state; triggering nested component updates from render is not allowed. If necessary, trigger nested updates in componentDidUpdate.
```

Turns out it was because I forgot to pass a thunk as an event handler, i.e. missing the `() =>` for some `<button onClick={ () => foobar }>`. Various little issues like this.

In the end though, things worked out, and it appeared that I didn't even need `redux-thunk`: by just using closures in a way that makes sense to me, things just worked.

Initial page view:

![image](https://user-images.githubusercontent.com/1837369/91454198-cab82d00-e8d4-11ea-8d75-b37d1798a723.png)

After clicking the "Start" button, the clock turns green and starts to tick:

![image](https://user-images.githubusercontent.com/1837369/91454420-0a7f1480-e8d5-11ea-9631-198a8bceefaf.png)

That's a decent amount of Redux for one day!

Since it's just a two-file implementation, if you download the HTML file and the JS file, serve them up using any HTTP server, you can click through my React/Redux creation too:

- [react-playground.html](https://github.com/easoncxz/twitanalysis/blob/35095f4ada8d37a25ff8b5b2fcb4f642d8701357/frontend-app/react-playground.html)
- [react-playground.js](https://github.com/easoncxz/twitanalysis/blob/35095f4ada8d37a25ff8b5b2fcb4f642d8701357/frontend-app/react-playground.js)