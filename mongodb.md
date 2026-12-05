
____

> [!NOTE]
> These snippets use legacy `mongo` shell syntax (`update(..., { multi: true })`),
> removed in MongoDB 6.0 in favor of `mongosh` and `updateMany()`.

to remove a field from a collection
```js
db.examples.update({}, { $unset: {'tags.words':1} }, { multi: true });
```

to list a collection with certain fields
```js
db.exmaples.find({}, { name:1, source:1 });
```
