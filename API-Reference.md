# Taggd

## Constructor
```js
new Taggd(image, options, data);
```

- `HTMLElement image`: should be a DOM element. This is wrapped inside a container, and tags are siblings.
- `Object options`: (optional) an object of [options](#options).
- `Array data`: (optional) an array of [Tags](#taggd.tag).

# Taggd.Tag

## Constructor
```js
new Taggd.Tag(position, text, buttonAttributes, popupAttributes);
```

- `Object position`: an object containing an `x` and `y`-value.
- `Function|String text`: a string of text, or a function that returns a string.
- `Object buttonAttributes`: (optional) an object containing key-value pairs resembling attributes for the button.
- `Object popupAttributes`: (optional) an object containing key-value pairs resembling attributes for the popup.

The `text`-argument can be a function that accepts a `Taggd.Tag` instance:

```js
function generateText(tag) {
  return JSON.stringify(tag.position);
}

const position = { x: 0, y: 0, };
const tag = new Taggd.Tag(position, generateText);
```

The above will display `{"x":0,"y":0}` as text in the popup.

# Options
TODO: List possible options