Today I'm writing the missing piece that makes the backend serve some frontend code and apps. On this basis, we can add the whole frontend toolchain later.

Reading:

- How to load up React? -- [via script tags](https://reactjs.org/docs/add-react-to-a-website.html#add-react-in-one-minute)
- How to do bundling? -- try [jspm](https://jspm.org/) to side-step bundling altogether for now

That leave us with vanilla JavaScript on an HTML file, from-scratch, which is the starting point of this exercise. Basically I'm working on [issue 1](https://github.com/easoncxz/twitanalysis/issues/1). The result is a tonne of ridiculous detail and Haskell WAI middleware shenanigans to serve static files, but stuff worked in the end.

Screenshots:

Visiting <http://localhost:5000/static/index.html>:

![image](https://user-images.githubusercontent.com/1837369/90527160-59d29000-e1c5-11ea-94c9-6dbf496384f7.png)

After clicking the button:

![image](https://user-images.githubusercontent.com/1837369/90527263-74a50480-e1c5-11ea-8d4a-ba49a23945c9.png)

It's worth mentioning that I deliberately tried out the ES2015 module system by using `type="module"`:

```html
<script type="module" src="app.js"></script>
```

```javascript
// app.js
import { getMessage } from './dependencies.js';
```

Lo and behold, indeed I see my browser making two network requests to my server --- one for each JS file imported:

![image](https://user-images.githubusercontent.com/1837369/90528000-4116aa00-e1c6-11ea-8f99-e01fc281bc55.png)

This is a pretty solid foundation. If I were to write an entire front-end application using no JavaScript frameworks, this would still provide me with all the power that ES2015 has to offer. Neat! 

Read the Git log for more commentary:

```
git log --since=2020-08-18 --until=2020-08-19
```