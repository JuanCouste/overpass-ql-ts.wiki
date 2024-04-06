[OverpassState] is composed of several interfaces that represents cohesive things you can do with statements.  
With overpass-api you have sets that hold the state of your query, this class sort-of represents that.  
It may in the future do some checks regarding use of sets, that are currently not implemented.  
ie: not allowing using a set that was not initialized

[OverpassTargetState] represents statements that operate on nodes, ways, relations, or their combinations.
The following are sortof equivalent
```javascript
const s: OverpassState = getTheStateSomehow();
s.node.byId(1);
s.byId("node", 1);
s.byId(OverpassQueryTarget.Node, 1);
```
The difference is the last one can be used with functions & parameters => ParamItem\<OverpassQueryTarget\>

Warning **names are not the happiest**
* [OverpassTargetState].**query**  
  Represents equals, not equals, exits, not exits and regexp matches  
  Follow with [OverpassQueryFilter]
* [OverpassTargetState].**bbox**
  ```javascript
  s.node.bbox([10, 11, 12, 13]) // node(10, 11, 12, 13)
  ```
* [OverpassTargetState].**byId**
  ```javascript
  s.node.byId(1) // node(1)
  ```
* [OverpassTargetState].**inside**
  ```javascript
  s.node.inside([[10, 11], [12, 13]) // node(poly:"10 11 12 13")
  ```
* [OverpassTargetState].**filter**
  ```javascript
  s.node.filter(e => e.id().eq(1)) // node(if: (id() == 1))
  ```

[OverpassState]: https://github.com/JuanCouste/overpass-ql-ts/blob/chaining/src/model/api/state.ts
[OverpassTargetState]: https://github.com/JuanCouste/overpass-ql-ts/blob/chaining/src/model/api/state.ts
[OverpassQueryFilter]: https://github.com/JuanCouste/overpass-ql-ts/wiki/4-%E2%80%90-OverpassQueryFilter

Follow with [OverpassQueryFilter]  
Follow with [ComposableOverpassStatement](https://github.com/JuanCouste/overpass-ql-ts/wiki/5-%E2%80%90-ComposableOverpassStatement)  
Follow with [AndChainableOverpassStatement](https://github.com/JuanCouste/overpass-ql-ts/wiki/6-%E2%80%90-AndChainableOverpassStatement)  