[OverpassState] is composed of several interfaces that expose cohesive things you can do with statements.  
With overpass-api you have sets that hold the state of your query, this type sort-of represents that.  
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
* [OverpassTargetState].**query** `deprecated use *byTags*`
* [OverpassTargetState].**byTags**  
  ```javascript
  s.node.byTags({ name: "SomeName" }) // node ["name"="SomeName"]
  ```
  Checkout [Tags]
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
  s.node.inside([[10, 11], [12, 13]]) // node(poly:"10 11 12 13")
  ```
* [OverpassTargetState].**filter**  
  filter expects a callback that returns an [OverpassEvaluator]<boolean>
  ```javascript
  s.node.filter(e => e.id().eq(1)) // node(if: (id() == 1))
  ```
  Checkout [Evaluators]

[OverpassState]: https://github.com/JuanCouste/overpass-ql-ts/blob/chaining/src/model/api/state.ts
[OverpassTargetState]: https://github.com/JuanCouste/overpass-ql-ts/blob/chaining/src/model/api/state.ts
[Tags]: https://github.com/JuanCouste/overpass-ql-ts/wiki/Tags
[Evaluators]: https://github.com/JuanCouste/overpass-ql-ts/wiki/Evaluators
[OverpassEvaluator]: https://github.com/JuanCouste/overpass-ql-ts/blob/chaining/src/model/parts/evaluator/evaluator.ts

Follow with [Composing](https://github.com/JuanCouste/overpass-ql-ts/wiki/Composing)  