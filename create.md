This function creates a new `HTMLElement` object in JavaScript.

## Parameters

The `create` function requires an `options` object as a parameter. The object has the following properties:

Property | Type | Required? | Notes
---|---|---|---
`tag` | `string` | Yes | The `tag` property defines what kind of `HTMLElement` object will be returned. For example, if given `p`, you will receive an `HTMLParagraphElement` object.
`attrs` | `object` | No | This object is a dictionary of the attributes that you would like the new `HTMLElement` object to have.
`classes` | `string[]` | No | This array of strings sets the classes for the `HTMLElement` object.
`children` | `NodeListOf<HTMLElement>` _or_ `HTMLElement[]` | No | You can pass a `NodeList` or an array of other `HTMLElement` objects to add children to the new `HTMLElement` object being created.
`text` | `string` | No | If provided, this will be used as the `innerText` of the `HTMLElement` object. If you provide both `children` and `text`, the `children` will override the `text`.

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