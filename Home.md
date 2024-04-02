We'll cover how [standard queries](https://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL) relate to [overpass-ql-ts](https://github.com/JuanCouste/overpass-ql-ts) queries.

## Introduction

In order to write queries you will need to have an instance of **[OverpassApiObject]**.  
This represents an overpass-api you can execute queries on, you can get one with DefaultOverpassApi.  
Alternatively, if you know the constraints of the platform you are on, you may use FetchOverpassApi, XMLOverpassApi or HttpOverpassApi.  
All of those can receive an interpreter and status url, to point to any overpass-api, or fallback to [Main Overpass API instance](https://overpass-api.de/api/interpreter).

[OverpassApiObject] will expose the functionality to build and execute queries, you will have several ways to do it.
* [OverpassApiObject].**execQuery**  
  You can use a raw query, either you write it yourself, or use [OverpassApiObject].**buildQuery**
  ```javascript
  api.execQuery("[out:json]; node(1); out body;");
  
  const query = api.buildQuery(s => s.node.byId(1), { verbosity: OverpassOutputVerbosity.Body }, { format: OverpassFormat.JSON } );
  // ...
  api.execQuery(query);
  ```
* [OverpassApiObject].**exec** & [OverpassApiObject].**execJson**  
  You can execute a declaratively built query
  ```javascript
  api.exec({ format: OverpassFormat.JSON }, s => s.node.byId(1), { verbosity: OverpassOutputVerbosity.Body });

  api.execJson(s => s.node.byId(1), { verbosity: OverpassOutputVerbosity.Body });
  ```
* [OverpassApiObject].**createFunction**  
  You can pre-build parts of the query and leave "slots" for where parameters can be used
  ```javascript
  const getById: OverpassApiFunction<[number], OverpassSettingsNoFormat, OverpassOutputOptions> = 
      api.createFunction([ParamType.Number], (s, id: ParamItem<number>) => s.node.byId(id));

  getById(1);
  ```
  To have the best type inference / experience, just use ParamItem,  
  unless you'll store the function somewhere that needs typing so use OverpassApiFunction

#### Follow with [OverpassState](https://github.com/JuanCouste/overpass-ql-ts/blob/chaining/src/model/api/state.ts)

[OverpassApiObject]: https://github.com/JuanCouste/overpass-ql-ts/blob/chaining/src/model/api/object.ts