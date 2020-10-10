After a reasonable-night's sleep, and getting my TypeScript to compile, I have things working:

# Send-tweet

![image](https://user-images.githubusercontent.com/1837369/95666069-d2950d80-0bb2-11eb-8ec6-7611b18b1130.png)

The tweet was indeed actually sent:

![image](https://user-images.githubusercontent.com/1837369/95666077-ed678200-0bb2-11eb-80b8-c722551e0f36.png)

- <https://twitter.com/easoncxz/status/1315052931427696641>

# Gotcha: you gotta pass the current state!

I made the mistake of passing the initial-state to the component, constantly, instead of passing the current-state dynamically. This diff fixes the issue:

```diff
diff --git a/frontend-app/src/main.tsx b/frontend-app/src/main.tsx
index 14cc13e..6319926 100644
--- a/frontend-app/src/main.tsx
+++ b/frontend-app/src/main.tsx
@@ -191,7 +191,7 @@ const mountPoint = document.getElementById('react-mountpoint');
 store.subscribe(() => {
   ReactDOM.render(
     <App
-      model={init}
+      model={store.getState()}
       dispatch={store.dispatch}
       actions={actionsOf(store.dispatch)}
     />,
```

Isn't that silly! This is exactly the sort of bug that is easily found and fixed after even a half-decent night's sleep.

I debugged this by:

- Checking whether `<input type="text">`, `<input type="textarea">`, and `<textarea>` make a difference.
- Omitting the `value={someModel}` property on the `<input>`/`<textarea>` element, making it an uncontrolled element, and then
  - Running a `console.log` line inside my reducer, in the branch I expect.
  - I see messages ("actions") being processed.

Once I had confidence that my hand-rolled React-Redux binding is doing at least _something_, it took me less than a minute to figure out the rest.

# Gotcha: Twitter API URLs need `.json` suffix!

Now we can see the authorising user being inspected:

![image](https://user-images.githubusercontent.com/1837369/95666243-4a176c80-0bb4-11eb-81fe-df95ab33b12f.png)

After clicking "Tell me who I am":

![image](https://user-images.githubusercontent.com/1837369/95666234-28b68080-0bb4-11eb-9116-ffbd994500f1.png)

I was wondering why I was getting `HTTP 404` --- it's because it genuinely is a 404!

# Technical details

API used:

- [`GET account/verify_credentials.json`](https://developer.twitter.com/en/docs/twitter-api/v1/accounts-and-users/manage-account-settings/api-reference/get-account-verify_credentials)
- [`POST statuses/update.json`](https://developer.twitter.com/en/docs/twitter-api/v1/tweets/post-and-engage/api-reference/post-statuses-update)

Potential improvement:

- Use someone's already-written Twitter API type definitions: [`abraham/twitter-d`](https://github.com/abraham/twitter-d)