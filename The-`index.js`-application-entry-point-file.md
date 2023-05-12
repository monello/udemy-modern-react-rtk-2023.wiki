## Intro

This is the main entry point or startup file that is called when the application is initially loaded.

We normally keep this file quite basic and is generally used to load the `<App />` component.

This file (specifically what we pass here to the `render()` function) is the very top-level of the application.

Anything that you want to make available to your entire application can be added to this file.
 - Site-wide Theme
 - State management provider
 - Routing Providers
etc.

These are discussed in more detail later as their topics become relevant.

## Location

This file is usually located directly in the `src` folder.

```
`src/index.js`
```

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

