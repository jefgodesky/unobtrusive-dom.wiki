This function creates a new `HTMLElement` object in JavaScript.

## Parameters

<dl>
<dt><code>options</code></dt>
<dd>
The function takes an object as a parameter with the following properties:
<dl>
<dt><code>tag</code></dt>
<dd>A string that defines what kind of <code>HTMLElement</code> object will be returned. For example, if given <code>p</code>, you will receive an <code>HTMLParagraphElement</code> object.</dd>
<dt><code>attrs</code> (optional)</dt>
<dd>An object that provides a dictionary of the attributes that you would like the new <code>HTMLElement</code> object to have.</dd>
<dt><code>classes</code> (optional)</dt>
<dd>An array of strings that become the classes of the new <code>HTMLElement</code> object. From v0.2.2 onwards, this array can include strings and/or `null` values. The `null` values are filtered out, but this allows you to use ternary operators in the same array where you define your classes for conditional classes, without extra filtering operations.</dd>
<dt><code>children</code> (optional)</dt>
<dd>This property can be either a <code>NodeListOf&lt;HTMLElement&gt;</code> or an array of <code>HTMLElement</code> objects. It provides the children that should be appended to the new <code>HTMLElement</code> object created.</dd>
<dt><code>text</code> (optional)</dt>
<dd>If provided, this will be used as the text of the <code>HTMLElement</code> object. If you provide both <code>children</code> and <code>text</code> in your <code>options</code> object, the text will become the first text node child, followed by the child nodes you provide. If you want to control the order of text nodes and other children, create the text nodes with <code>document.createTextNode</code> and add them to the <code>NodeList</code> or array provided for <code>children</code>.</dd>
</dl>
</dd>
</dl>

## Examples

For each of the examples below, let’s assume you run the code provided on an empty page. The comments in each show what you can expect the body of the page to be after running the code.

### Creating a paragraph

```typescript
import { create } from 'unobtrusive-dom'

const p = create({ tag: 'p', text: 'Hello, world!' })

// <body>
//   <p>Hello, world!</p>
// </body>
```

### Creating a paragraph with a set of classes

```typescript
import { create } from 'unobtrusive-dom'

const classes = ['example', 'paragraph']
const p = create({ tag: 'p', classes, text: 'Hello, world!' })

// <body>
//   <p class="example paragraph">Hello, world!</p>
// </body>
```

### Creating an element with a mix of text nodes and other children

```typescript
import { create } from 'unobtrusive-dom'

const children = [
  document.createTextNode('This is both '),
  create({ tag: 'strong', text: 'strong' }),
  document.createTextNode(' and '),
  create({ tag: 'em', text: 'emphasized' }),
  document.createTextNode('.')
]
document.body.appendChild(create({ tag: 'p', children })

// <body>
//   <p>This is both <strong>strong</strong> and <em>emphasized</em>.</p>
// </body>
```

While this illustrates some of the ways that you can use the `children` property, in cases like this, you may find this easier:

```typescript
import { create } from 'unobtrusive-dom'

const p = create({ tag: 'p' })
p.innerHTML = 'This is both <strong>strong</strong> and <em>emphasized</em>.'
document.body.appendChild(p)

// <body>
//   <p>This is both <strong>strong</strong> and <em>emphasized</em>.</p>
// </body>
```

### Creating an image

```typescript
import { create } from 'unobtrusive-dom'

const src = '/path/to/image/puppy.jpg'
const alt = 'Such a good boy!'
document.body.appendChild(create({ tag: 'img', attrs: { src, alt } }))

// <body>
//   <img src="/path/to/image/puppy.jpg" alt="Such a good boy!">
// </body>
```

### Creating a figure

```typescript
import { create } from 'unobtrusive-dom'

const src = '/path/to/image/puppy.jpg'
const caption = 'Such a good boy!'
const img = create({ tag: 'img', attrs: { src, alt: caption } })
const figcaption = create({ tag: 'figcaption', text: caption })
document.body.appendChild(create({ tag: 'figure', children: [img, figcaption] }))

// <body>
//   <figure>
//     <img src="/path/to/image/puppy.jpg" alt="Such a good boy!">
//     <figcaption>Such a good boy!</figcaption>
//   </figure>
// </body>
```