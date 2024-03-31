This function removes one or more classes from an `HTMLElement` object.

## Parameters

<dl>
<dt><code>el</code></dt>
<dd>This is the <code>HTMLElement</code> object from which you would like to remove one or more classes.</dd>
<dt><code>classes</code></dt>
<dd>The class or classes you would like to remove from the <code>HTMLElement</code> object. As of v0.2.4, this can include strings and/or `null` values. The `null` values are filtered out, but this allows you to use ternary operators in the same array where you define your classes for conditional classes, without extra filtering operations.</dd>
</dl>

## Examples

In each of the examples below, let’s assume that you have a body like this:

```html
<body>
  <div id="example1"></div>
  <div id="example2" class="foo"></div>
  <div id="example3" class="bar"></div>
  <div id="example4" class="foo bar"></div>
</body>
```

The comments in each example show what you can expect the body of the page to be after running the code.

### Removing a class

```typescript
import { removeClass } from 'unobtrusive-dom'

removeClass(document.getElementById('example1'), 'foo')
removeClass(document.getElementById('example2'), 'foo')
removeClass(document.getElementById('example3'), 'foo')
removeClass(document.getElementById('example4'), 'foo')

// <body>
//   <div id="example1"></div>
//   <div id="example2"></div>
//   <div id="example3" class="bar"></div>
//   <div id="example4" class="bar"></div>
// </body>
```

### Removing multiple classes

```typescript
import { removeClass } from 'unobtrusive-dom'

removeClass(document.getElementById('example1'), 'foo', 'bar')
removeClass(document.getElementById('example2'), 'foo', 'bar')
removeClass(document.getElementById('example3'), 'foo', 'bar')
removeClass(document.getElementById('example4'), 'foo', 'bar')

// <body>
//   <div id="example1"></div>
//   <div id="example2"></div>
//   <div id="example3"></div>
//   <div id="example4"></div>
// </body>
```