```js
OnShow.propTypes = {
    handlers: PropTypes.shape({
        enter: PropTypes.func.isRequired,
        leave: PropTypes.func,
    }).isRequired,
    once: PropTypes.bool,
    throttleInterval: PropTypes.number,
    conditionSet: PropTypes.arrayOf(PropTypes.func),
    children: PropTypes.oneOfType([
        PropTypes.arrayOf(PropTypes.node),
        PropTypes.node,
    ]).isRequired,
}

function OnShow(props: InferProps<typeof OnShow.propTypes>): JSX.Element
```
## Definition
A functional component for the `onShow` event.
## Parameters
* `handlers`: An `Object` of handler functions: `enter`(mandatory) and `leave`(optional when `once` is true).
* `once`: A `boolean` value for indicating if the event should only be triggered once. Default value is `true`.
* `throttleInterval`: A `number` value for denoting frequency between function calls. Default value is `100`. [Detailed Explanation](https://stackoverflow.com/questions/25991367/difference-between-throttling-and-debouncing-a-function)
* `conditionSet`: An `Array` of `ConditionFunction`. Default value is for object detection. For more info please look at [onShow](https://github.com/solaristudio/react-on-show/wiki/onShow-Standard)
