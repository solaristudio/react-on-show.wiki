```js
OnShow.propTypes = {
    handler: PropTypes.func.isRequired,
    offset: PropTypes.number,
    delay: PropTypes.number,
    children: PropTypes.oneOfType([
        PropTypes.arrayOf(PropTypes.node),
        PropTypes.node,
    ]).isRequired,
}
function OnShow(props: InferProps<typeof OnShow.propTypes> )
```
## Definition
A component implemented upon `onShow` function. 
## Parameters
Please refer to [onShow](https://github.com/solaristudio/react-on-show/wiki/onShow-Minimal) for parameters. Since component uses the function's parameters.