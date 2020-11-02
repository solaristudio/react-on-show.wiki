`Minimal` version is about three times more lightweight than the `standard` version. It is a convenient choice for the developers who only plan to use `onShow` event once.
```js

function Cube() {
  const ref = useRef(null)
  const changeColor = () => {
    ref.current.style.background = 'blueviolet'
  }
  return (
    <OnShow handler={changeColor}>
      <div ref={ref} id="shape" />
    </OnShow>
  )
}
```
<a href="https://scrimba.com/scrim/cQRD2Qcr"><img src="https://github.com/solaristudio/react-on-show/blob/main/assets/scrimba-button-blue.png" alt="Scrimba" /></a>