Today I'm writing the missing piece that makes the backend serve some frontend code and apps. On this basis, we can add the whole frontend toolchain later.

Reading:

- How to load up React? -- [via script tags](https://reactjs.org/docs/add-react-to-a-website.html#add-react-in-one-minute)
- How to do bundling? -- try [jspm](https://jspm.org/) to side-step bundling altogether for now

That leave us with vanilla JavaScript on an HTML file, from-scratch, which is the starting point of this exercise. Basically I'm working on [issue 1](https://github.com/easoncxz/twitanalysis/issues/1). The result is a tonne of ridiculous detail and Haskell WAI middleware shenanigans to serve static files, but stuff worked in the end.

Read the Git log!

```
git log --since=2020-08-18 --until=2020-08-19
```