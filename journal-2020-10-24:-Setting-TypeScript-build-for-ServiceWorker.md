It's my first encounter with a non-DOM global context for client-side JavaScript.

Follow the ticket:

- <https://github.com/easoncxz/twitanalysis/issues/17#issue-725491907

# Got my first ServiceWorker running

Basically following this MDN guide:

- <https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API/Using_Service_Workers>

The main console shows a successful message for the `register` async action:

![image](https://user-images.githubusercontent.com/1837369/97082458-5694ce00-1666-11eb-961d-a1d23101ca15.png)

The "Application" tab shows a ServiceWorker running:

![image](https://user-images.githubusercontent.com/1837369/97082476-82b04f00-1666-11eb-81f3-f1d311b0875d.png)

Following Firefox's links to inspect the ServiceWorker, we can also see the output produced by `console.log` calls from the ServiceWorker script:

![image](https://user-images.githubusercontent.com/1837369/97082498-b55a4780-1666-11eb-8f4d-5a3b0f7e76f9.png)

Commit involved:

- [`bd44125`](https://github.com/easoncxz/twitanalysis/commit/bd441257bf9a05b067326734e407784be9b2d75e)

