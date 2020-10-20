I was able to insert and delete data to and from an object-store in IndexDB on some DOM button-click event.

# Intro material

- Two Google Developers short videos that are basically the same, and a good guide to the concepts:
  - <https://www.youtube.com/watch?v=VNFDoawcmNc>
  - <https://www.youtube.com/watch?v=vCumk1sXHcY>
- MDN's guide -- it's a map of the IndexedDB landscape: <https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API>
- Google's `idb` npm package: <https://www.npmjs.com/package/idb>
  - It has very-strong TypeScript types included in the npm package (up to and including defining the database schema as a type). Together with TypeScript tooling and reading some `.d.ts` source as a poor-man's API docs, it's very helpful in piecing together the parts.

# Process

I first tried to perform some actions on page-load, inside `main.ts`, but I soon realised that I could just as easily put the effects on event-listeners on my buttons.

And so, I have this demo ready:

# Demo

I easily added a new page for holding this experiment. Initially, I ensured that my IndexedDB database (IDBDatabase) for my origin in this browser is empty, either by starting from scratch, or by right-click and deleting the IDBDatabase:

![image](https://user-images.githubusercontent.com/1837369/96577117-ac4c3c00-132f-11eb-9588-8dd588a779c3.png)

As seen, there's nothing to be seen in the "Storage" tab.

Now if I click the "Insert some data" button: after some silence (there's no UI feedback at all)

![image](https://user-images.githubusercontent.com/1837369/96576205-54610580-132e-11eb-9560-916be492e509.png)

We can see that some data appeared:

![image](https://user-images.githubusercontent.com/1837369/96576941-62635600-132f-11eb-8220-9e4884b5db8b.png)

Indeed, some logging appeared in my console as well, indicating that some stuff is happening:

![image](https://user-images.githubusercontent.com/1837369/96577380-0816c500-1330-11eb-912f-4223ce2400fd.png)

```
Inside openDB.upgrade                                                   idb-fiddle .ts:36:10
Opened IDBPDatabase: Proxy { <target>: IDBDatabase, <handler>: {…} }    idb-fiddle .ts:61:10
Using transaction: Proxy { <target>: IDBTransaction, <handler>: {…} }   idb-fiddle .ts:71:10
Using objectStore: Proxy { <target>: IDBObjectStore, <handler>: {…} }   idb-fiddle .ts:72:10
About to commit transaction                                             idb-fiddle .ts:76:10
```

The data matches what I hard-coded in my code:

```typescript
// src/idb-fiddle.ts

type Thing = {
  id: string;
  foo: string;
  bar: number;
};

export const things: Thing[] = [
  { id: 'thing-one', foo: 'foo', bar: 3 },
  { id: 'other-thing', foo: 'nothing', bar: 3000 },
];
```

# Planning some integration

## How many `IDBPDatabase` instances, and what shall their lifetimes be?

Since I'm using Redux, state has to be held in the Redux store. How should I handle the `db: IDBPDatabase` instance involved? While I _could_ easily keep a field like `currentDB?: IDBPDatabase` in my `Model` type, but that would make my Model not serialisable, and I lose good Redux properties, which means maybe I shouldn't just do it.

StackOverflow has some discussion about this:

- <https://stackoverflow.com/questions/40593260/should-i-open-an-idbdatabase-each-time-or-keep-one-instance-open>

TL;DR: it seems fine to `openDB` for every data operation --- which is kind of what I'm already doing. We can probably work with some excessive use of some function like:

```typescript
function withDb<T>(action: (db: IDBPDatabase) => Promise<T>): Promise<T>;
```

without worrying about performance.

## How does the clearly-stateful IndexedDB fit in to Redux state-management?

Also highly relevant: a discussion about how to handle IndexedDB state, which is state, but seems like it needs to be external to the Redux store:

- <https://stackoverflow.com/questions/33992812/how-to-integrate-redux-with-very-large-data-sets-and-indexeddb/34031497>

## Other state-persisting concerns

Some pages out from this excellent book:

- <https://read.reduxbook.com/markdown/part2/12-clientside-persistance.html>

## How to run database migrations?

Use a subtle switch-case fall-through on the old version number. Google describes it fairly clearly here:

- <https://developers.google.com/web/ilt/pwa/working-with-indexeddb#using_database_versioning>

```javascript
var dbPromise = idb.open('test-db7', 2, function(upgradeDb) {
  switch (upgradeDb.oldVersion) {
    case 0:
      upgradeDb.createObjectStore('store', {keyPath: 'name'});
    case 1:
      var peopleStore = upgradeDb.transaction.objectStore('store');
      peopleStore.createIndex('price', 'price');
  }
});
```

As such, the `upgrade(db, oldVersion, newVersion, transaction)` function will be append-only in its source code (must not re-write existing migrations), and is essentially the list of database migrations.

As to how such a switch-case correspond to IndexedDB database schema definitions expressed in `idb` TypeScript types, maybe see the `idb` npm README in this section:

- <https://www.npmjs.com/package/idb#opting-out-of-types>

As more technical detail into how versions change and how to migrate the database, compare:

- The [`openDB`](https://www.npmjs.com/package/idb#opendb) from `idb`, which has:
  - `upgrade(db, oldVersion, newVersion, transaction)`: like `upgradeneeded` from `IDBOpenDBRequest`,
  - `blocked`: like `blocked` from `IDBOpenDBRequest`,
  - `blocking`: like `versionchange` from `IDBDatabase`, and
  - `terminated`: like `close` from `IDBDatabase`.
- The MDN page on [`IDBDatabase`](https://developer.mozilla.org/en-US/docs/Web/API/IDBDatabase), which has:
  - `versionchange`
  - `close`
- The MDN page on [`IDBOpenDBRequest`](https://developer.mozilla.org/en-US/docs/Web/API/IDBOpenDBRequest), which has:
  - `upgradeneeded`
  - `blocked`