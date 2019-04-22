(note that apps are internally known as extensions because I couldn't decide which to call them; I should've called them apps as well since "app" is shorter than "extension"; oh well)

Ugwisha apps add extra functionality to Ugwisha. This is to:

1. allow the extra features to be disabled
2. allow third-party features

Apps are defined by a JS file, which is cached offline; here's an example: https://sheeptester.github.io/hello-world/test-ugwisha-extension.js

Apps have to call `UgwishaExtensions.register` with an object containing some information about the app:

- `id` contains the ID of the app; it shouldn't collide with any other ID; it can be any string
- `wrapper` is an HTML element that gets added to the DOM when the app is selected
- `name` is the display name of the app
- `url` is the URL of the extension
- `icon` (optional) is an image URL which gets cached offline
- `styles` (optional) is the path to a CSS file that can be added along with the app
- `sources` (optional) is an array of additional URLs that should be cached offline
- `beforeAdd`, `afterAdd`, `beforeRemove`, `afterRemove` (all optional) are fired when the corresponding events happen to the wrapper

Apps have access to everything Ugwisha has access to, such as the DOM. With great power comes great responsibility.

# Example extension code

```js
UgwishaExtensions.register((() => {
  const wrapper = document.createElement('div');
  wrapper.innerHTML = `<p>Hello world!</p>`;

  return {
    id: 'demo-extension',
    wrapper: wrapper,
    name: 'Demo',
    icon: './path/to/icon.svg',
    url: 'https://example.com/path/of/demo.js'
  };
})());
```