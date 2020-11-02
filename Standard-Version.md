`standard` versions are more comprehensive and offering much more flexibility. Yet they are a lot complex to use. Let's dive in with a basic example: 
```js
function Main() {
  const ref = useRef(null)
  const changeText = (el, newText) => {
    el.innerHTML = newText
  }
  return (
    <OnShow handlers={{
      enter: () => changeText(ref.current, 'Element is now visible')
    }}>
      <h1 ref={ref}>Hello world!</h1>
    </OnShow>
  )
}
```
<a href="https://scrimba.com/scrim/cNkGQLfL"><img src="https://github.com/solaristudio/react-on-show/blob/main/assets/scrimba-button-blue.png" alt="Scrimba" /></a>