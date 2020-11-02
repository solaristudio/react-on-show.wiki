## `More powerful yet heftier`
`standard` versions are likely to be more comprehensive and offering much more flexibility. Yet they are a lot hard to use. Let's dive in with a basic example: 
```js
// index.js

function Main() {
  const ref = useRef(null)
  const changeText = (el, newText) => {
    el.style.innerHTML = newText
  }
  return (
    <OnShow handlers={{
      enter: () => changeText(ref.current, 'Element is now visible.')
    }}>
      <h1 ref={ref}>Hello world!</h1>
    </OnShow>
  )
}

```