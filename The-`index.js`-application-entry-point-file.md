## Example

```javascript
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";

const el = document.getElementById('root');

const root = ReactDOM.createRoot(el);

root.render(
    <React.StrictMode>
        <App />
    </React.StrictMode>
);
```

## Description
1. Use plain JavaScript to target the DOM element that we want to inject the React App into.
   
Here we use `createAlementById('root)` but `querySelector('#root`)` would also work. The point is we want to get a handle on the element in the `public/index.hrml` that has the `id` attribute of `root`

```HTML
<div id="root"></div>
```
   
2. Next we pass this element to `ReactDOM` using the `createRoot()` function to link our React app up with the target HTML element and get access to the Virtual DOM via `ReactDOM`.
3. Finally we inject React components into the Virtual DOM via the `.render()` function.

