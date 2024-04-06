Queries can be filtered by tags, and there is a couple ways to do it.  
The [OverpassTargetState].**byTags** method can receive raw tags or a callback that will build the tags.  
The callback provides an instance of [OverpassTagFilterBuilder], which exposes functionality to create tag filters.  

* [OverpassTagFilterBuilder].**equals**
  ```javascript
  b.equals("value") // ["sometag"="value"]
  ```
* [OverpassTagFilterBuilder].**exists**
  ```javascript
  b.exists() // ["sometag"]
  ```
* [OverpassTagFilterBuilder].**regExp**
  ```javascript
  b.regExp(/^yes$/) // ["sometag"~"^yes$"] or [~"sometag"~"^yes$"]
  ```
* [OverpassTagFilterBuilder].**not**
  ```javascript
  b.not.equals("value") // ["sometag"!="value"]
  ```



[OverpassTargetState]: https://github.com/JuanCouste/overpass-ql-ts/blob/chaining/src/model/api/state.ts
[OverpassTagFilterBuilder]: https://github.com/JuanCouste/overpass-ql-ts/blob/chaining/src/model/api/query.ts