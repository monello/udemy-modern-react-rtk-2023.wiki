# Injecting variables into JSX

You can inject variables into your JSX using a set of curly braces: `{variable_name}`

```javascript
function App() {
    let message = 'Bye there!';
    if (Math.random() > 0.5) {
        message = 'Hi there!';
    }
    const someNumber = 1234;
    const someBoolean = true;
    const someArray = [1, 2, 3];
    const someObject = {
        foo: "foo",
        bar: "bar"
    };
    return <>
        <h1>{message}</h1>
        <p>Some number: {someNumber}</p>
        <p>Some boolean: {someBoolean}</p>
        <p>Some array: {someArray}</p>
        {/* <p>Some object: {someObject}</p> */}
    </>;
}
```

In the code snippet above, you see that we dynamically set the `message` variable based on the number returned by `Math.random()`

Inside the JSX we then inject the `message` variable using curly braces.

Curly braces used in this way will not render to the browser, only the content of the variable passed between them will be.

You should only pass numbers and text. Most other types will not break, but the output will probably not be what you want. Objects used in this way will break the app and print an error to the browser's console.