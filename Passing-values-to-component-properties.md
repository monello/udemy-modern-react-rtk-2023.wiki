```javascript
function App() {
    const value = 123;

    return <>
        <p>This should render an input that takes only numbers from 5 to 10 as input</p>
        <input
            type="number"
            value={value}
            min={5}
            max={10}
            style={{ border: "1px solid red" }}
        />
    </>;
}
```

We pass some values to the `input` component in the above snippet.

* **type** takes strings. In this case, you can just add it between a set of single or double quotes. strings can also be passed in this: `type={"number"}`, but as you can see this is the same except with an extra set of curly braces, hence most devs just drop the curly braces in this case.
* **value** is passed in as a variable
* **min** is a number, you pass this between curly braces without any quotes
* **style** is an object, you pass it in as ab object
