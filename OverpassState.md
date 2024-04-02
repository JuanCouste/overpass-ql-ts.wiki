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
The difference is the last one can be used with functions & parameters => ParamItem<OverpassQueryTarget>
 
[OverpassState]: https://github.com/JuanCouste/overpass-ql-ts/blob/chaining/src/model/api/state.ts
[OverpassTargetState]: https://github.com/JuanCouste/overpass-ql-ts/blob/chaining/src/model/api/state.ts