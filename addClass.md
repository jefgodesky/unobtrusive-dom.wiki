This function adds a new class to an `HTMLElement` object.

## Parameters

<dl>
<dt><code>el</code></dt>
<dd>This is the <code>HTMLElement</code> object that you would like to add a new class to.</dd>
<dt><code>classes</code></dt>
<dd>The class or classes that you would like to add to the <code>HTMLElement</code> object. As of v0.2.4, this can include strings and/or `null` values. The `null` values are filtered out, but this allows you to use ternary operators in the same array where you define your classes for conditional classes, without extra filtering operations.</dd>
</dl>

## Examples

In each of the examples below, let’s assume that you have a body like this:

```html
<body>
  <p id="example">Hello, world!</p>
</body>
```

The comments in each example show what you can expect the body of the page to be after running the code.

### Add a class

```typescript
import { addClass } from 'unobtrusive-dom'

const p = document.getElementById('example')
addClass(p, 'foo')

// <body>
//   <p id="example" class="foo">Hello, world!</p>
// </body>
```

### Add multiple classes

```typescript
import { addClass } from 'unobtrusive-dom'

const p = document.getElementById('example')
addClass(p, 'foo', 'bar')

// <body>
//   <p id="example" class="foo bar">Hello, world!</p>
// </body>
```