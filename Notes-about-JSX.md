# Notes about JSX

`JSX` is a special syntax that looks very much like `HTML`. It can even understand `HTML` elements too.
However, it is **not** `HTML`, but just special syntactical sugar that makes it easier to code the elements (components) we eventually want to display (render) to the browser.

1. We type `JSX`, because it's nice and clean, therefore easy to read. (looks like `HTML`). That is the only reason we type `JSX`.
2. A package called `Babel`, will then take all our `JSX` and convert it into `JS` syntax that can run in the browser (`JS` can run in any browser) 
3. The `JS` that `Babel` generates are functions that return React components in the format of an object

### Transpiling example

We type this:
```html
<h1>Hello world!</h1>
```

Babel understands JSX and translates it into JS that React understands, so we get the following:

```javascript
React.createElement("h1", null, "Hello world!")
```

You could directly type the above and it will work, but even this simple `h1` tag is more complicated to type than JSX

Try out some more complicated JSX and see what Babel returns and it will quickly become abundantly clear that JSX is much easier and readable to code.

https://babeljs.io/repl = a tool to show you what Babel magically turns your JSX into. The functions that React can understand.


The `createElement()` function returns the following object (React component)

```javascript
{
	$$typeof: Symbol(react.element),
	key: null,
	props: { children: 'Hello world~' },
	ref: null,
	type: 'h1'
}
```


## React.createElement(type, props, ...children)
`React.createElement()` takes 3 parameters"
1. **type**: valid React component type, the example above: `h1`
2. **props**: any arguments you want to send to the component. In the above example, we didn't send arguments
3. **...children** (optional): any components/content that you want to have displayed between the opening and closing tags of the component

`createElement()` is a function that returns an object

## Why can JSX only return 1 root element?

Why can I not do this in JSX?

```html
<h1>Hello world!</h1>
<p>Some content</p>
```

This is because the above JSX cannot be passed to the `React.createElement()` function.
Remember the `React.createElement()` element function needs a type, props and children, which the H1 tag provides, but then suddenly Babel finds this extra set of tags and it cannot pass it to the createElement function, there are no parameters to do this.

So how do I create multiple elements in a React component?

You wrap these 2 components into a single root component like this:

```html
<div>
	<h1>Hello world!</h1>
	<p>Some content</p>
</div>
```

It doesn't have to be a div, it can be any component, as long as the JSX has only a single root element/component.

Now Babel can work with this, and returns this JS:

```javascript
React.createElement(
	"div", 
	null, 
	React.createElement(
		"h1", 
		null, 
		"Hello world!"
	), 
	React.createElement(
		"p", 
		null, 
		"Some content"
	)
);
```

So it creates a `React.createElement()` function for the root-element, the `div` and for the children of this root `div` it creates a new `React.createElement()` function for each of these, as the 3rd, 4th, etc parameters to the first `createElement()` function.

Now you may think that this is a crappy solution because now I have to add extra "wrapper" elements to all my components... won't this make for really messy nested HTML?

And that it 100% correct. That is also why React created a very special component called a React Fragment, which serves as a valid single root element, but the `createElement()` function will ensure that no extra HTML is generated for the Fragment. It only serves as a root element, when you need one and don't want extra HTML to be generated.

This means you can do this instead of the above snippet (Note the empty tags):

```html
<>
	<h1>Hello world!</h1>
	<p>Some content</p>
</>
```

Bebel will generate this:

```javascript
React.createElement(
	React.Fragment, 
	null, 
	React.createElement(
		"h1", 
		null, 
		"Hello world!"
	), 
	React.createElement(
		"p", 
		null, 
		"Some content"
	)
);
```

This final HTML rendered to the browser will be:

```html
<h1>Hello world!</h1>
<p>Some content</p>
```


## Final Notes

`JSX` and the `React.createElement()` functions are equivalent. Technically you can use either, but JSX is just easier to type and read.
This means that `JSX` is actually a function and the function (`createElement()`) can take extra arguments (properties). The examples thus far did not make use of these properties, if they did it would be passed to the 2nd argument of the `createElement()` function. More on this later.

## Resources
https://babeljs.io/repl
https://react.dev/reference/react/createElement
[JSX Cheatsheet](https://jsx-notes.vercel.app/)