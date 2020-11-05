```js
export function onShow(
    element: HTMLElement,
    func: Function,
    options?: OnShowOptions
)
```
## Definition
A function which triggers given `func` when the `element` is shown.
## Parameters
`element`: An HTMLElement that can be obtained either from native document selectors or using <a href="https://reactjs.org/docs/refs-and-the-dom.html">`React Refs`</a>.

`func`: A `Function` which is to be triggered when the given element is shown.

`options`: An optional `Object` with two options:

- `offset`: A `number` value for specifying Y offset for the object. When offset is positive the upper limit for triggering becomes higher. Like when offset is 100, event does not trigger first appearance of the object. Instead after it reaches 100px below the startY of the object.
- `delay`: A `number` value for specifying delay time. This one is very similar to `offset` but instead of triggering on height, it depends on time.
> `Using those two basic properties, you can create some really cool animation effects.`
