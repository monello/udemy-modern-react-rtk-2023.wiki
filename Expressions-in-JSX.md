```javascript
<p>Time: {new Date().toLocaleTimeString()}</p>
```

In the JSX above you can see that it is also possible to inject JS snippets directly into the JSX. 
You will usually only inject small one-liners, when it is easier to read it in-line like this instead of creating a separate variable above it and then injecting the variable.