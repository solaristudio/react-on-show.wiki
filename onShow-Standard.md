```js
function onShow(
    element: HTMLElement,
    functions: FunctionSet,
    options?: OnShowOptions
): void | ErrorFunction
```
## Definition
Base function for the `OnShow` component since it solely depends on this.
## Paramaters
`element`: An HTMLElement that can be obtained either from native document selectors or using <a href="https://reactjs.org/docs/refs-and-the-dom.html">`React Refs`</a>.

`functions`: An `Object` contains two property: `enter` and `leave`. Both are in Function type. `enter` is mandatory. When `once` option is false, `leave` must be given or the function would return an `ErrorFunction`(A function type which throws an error).

`options`: An optional `Object` with three properties: 
* `once`: A `boolean` value which indicates if the onShow event should only be triggered once. Default value is `true`.
* `throttleInterval`: A `number` value which frequency between function triggers. As the value increases the sensitivity of the event is reduced.  Default value is 100.
* `conditionSet`: An `Array` value which consists of 4 ConditionFunction. `ConditionFunction` is a `Function` which takes `Graphics` object as an argument and returns `boolean` value. A `Graphics` object consists of 2 properties: `windowHeightValue` which is a `number` and selectedComponentClientRect which is a `DOMRect`. Those 4 Functions are predefined as `[to-bottom-enter, to-bottom-exit, to-up-enter, to-up-exit]`

All three properties are optional.
## Return
Returns either `void` or `ErrorFunction`.