Side buttons in `medium-draft` are referred to the buttons that appear when you click on the <kbd>+</kbd> button on the left of an empty line.

`Editor` of `medium-draft` accepts a prop called `sideButtons` that is an array with the following structure -

```javascript
{
  title: 'Image',
  component: ImageButtonComponent,
}
```

- `title` - Used as `key` while rendering the array of `sideButtons`. Each object in the array should have a unique value for `title`.
- `component` - The corresponding `React` component to be rendered that will act as the button.