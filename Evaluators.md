# 🚧👷🏻🚧

### [OverpassEvaluator]
* [OverpassEvaluator].**eq**
  ```javascript
  e => e.number(1).eq(1) // 1 == 1
  ```
* [OverpassEvaluator].**neq**
  ```javascript
  e => e.number(1).neq(1) // 1 != 1
  ```

### [OverpassBooleanEvaluator] : [OverpassEvaluator]
* [OverpassBooleanEvaluator].**not**
  ```javascript
  e => e.number(1).neq(1).not() // !(1 != 1)
  ```
* [OverpassBooleanEvaluator].**or**
  ```javascript
  e => e.boolean(true).or(false, e.boolean(true)) // "1" || "0" || "1"
  ```
* [OverpassBooleanEvaluator].**and**
  ```javascript
  e => e.boolean(true).and(false, e.boolean(true)) // "1" && "0" && "1"
  ```
* [OverpassBooleanEvaluator].**conditional**
* [OverpassBooleanEvaluator].**then**
  ```javascript
  e => e.boolean(true).conditional(e.number(1), e.number(2)) // "1" ? 1 : 2
  e => e.boolean(true).then(e.number(1)).else(e.number(2)) // "1" ? 1 : 2
  ```

### [OverpassMagnitudeEvaluator] : [OverpassEvaluator]
* [OverpassMagnitudeEvaluator].**lt** (<)
* [OverpassMagnitudeEvaluator].**le** (<=)
* [OverpassMagnitudeEvaluator].**ge** (>)
* [OverpassMagnitudeEvaluator].**gt** (>=)
  ```javascript
  e => e.number(1).lt(1) // 1 < 1
  ```

### [OverpassNumberEvaluator] : [OverpassMagnitudeEvaluator]
* [OverpassNumberEvaluator].**abs**
  ```javascript
  e => e.number(1).abs() // abs(1)
  ```
* [OverpassNumberEvaluator].**plus**
* [OverpassNumberEvaluator].**minus**
* [OverpassNumberEvaluator].**times**
* [OverpassNumberEvaluator].**dividedBy**
  ```javascript
  e => e.number(1).dividedBy(0) // 1 / 0
  ```
### [OverpassStringEvaluator] : [OverpassEvaluator]
* [OverpassStringEvaluator].**isNumber**
  ```javascript
  e => e.string("hi").isNumber() // is_number("hi")
  ```
* [OverpassStringEvaluator].**parseNumber**
  ```javascript
  e => e.string("1").parseNumber() // number("1")
  ```
* [OverpassStringEvaluator].**isDate**
  ```javascript
  e => e.string("2024-01-01T00:00:00.000Z").isDate() // is_date("2024-01-01T00:00:00.000Z")
  ```
* [OverpassStringEvaluator].**parseDate**
  ```javascript
  e => e.string("2024-01-01T00:00:00.000Z").parseDate() // date("2024-01-01T00:00:00.000Z")
  ```
* [OverpassStringEvaluator].**asBool**
  ```javascript
  e => e.string("1").asBool() // "1"
  ```

[OverpassEvaluator]: https://github.com/JuanCouste/overpass-ql-ts/blob/chaining/src/model/parts/evaluator/evaluator.ts
[OverpassBooleanEvaluator]: https://github.com/JuanCouste/overpass-ql-ts/blob/chaining/src/model/parts/evaluator/boolean.ts
[OverpassMagnitudeEvaluator]: https://github.com/JuanCouste/overpass-ql-ts/blob/chaining/src/model/parts/evaluator/magnitude.ts
[OverpassNumberEvaluator]: https://github.com/JuanCouste/overpass-ql-ts/blob/chaining/src/model/parts/evaluator/number.ts
[OverpassStringEvaluator]: https://github.com/JuanCouste/overpass-ql-ts/blob/chaining/src/model/parts/evaluator/string.ts