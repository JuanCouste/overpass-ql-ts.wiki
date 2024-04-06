Some statements are [ComposableOverpassStatement] which means they can be used in unions/difference or redirected to a set.  
* [ComposableOverpassStatement].**union**
  ```javascript
  s => {
    const street1 = s.node.byTags({ ["addr:street"]: "street 1" });
    const street2 = s.node.byTags({ ["addr:street"]: "street 2" });
    return street1.union(street2);
  } // (node ["addr:street"="street 1"]; node ["addr:street"="street 2"])
  ```
* [ComposableOverpassStatement].**difference**
  ```javascript
  s => {
    const street1 = s.node.byTags({ ["addr:street"]: "street 1" });
    const numberGreaterThan1000 = s.node.filter(e => e.getTag("addr:housenumber").parseNumber().gt(1000));
    return street1.difference(numberGreaterThan1000);
  } // (node ["addr:street"="street 1"]; - node (if: (number(t["addr:housenumber"]) > 1000)))
  ```
* [ComposableOverpassStatement].**toSet**
  ```javascript
  s => s.node.byId(1).toSet("n") // node(1)->.n
  ```

Some statements are [AndChainableOverpassStatement] which in addition to being composable, they can be joined in the same query.
* [AndChainableOverpassStatement].**and**
  ```javascript
  s => s.node.byId(1).and(c => c.byTags({ name: "Some name" })) // node (1) ["name"="Some name"]
  ```

[ComposableOverpassStatement]: https://github.com/JuanCouste/overpass-ql-ts/blob/chaining/src/model/api/state.ts
[AndChainableOverpassStatement]: https://github.com/JuanCouste/overpass-ql-ts/blob/chaining/src/model/api/state.ts