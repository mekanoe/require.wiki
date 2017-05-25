# Advanced Usage

## local().require(): Installing as a script instead of a resource

This isn't the recommended way of using this system; however, there is rudimentary support for it.

Assuming you've already added it to your `meta.xml` as `<script src="path/to/require.js" type="client" />`, you san simply do...

```js
let require

API.onResourceStart.connect(() => {
  require = resource.require.local(resource)

  // a local().require() doesn't need your resource name anymore...
  // it will still cache without @, in case you're using other libraries in the same way.
  const MyClass = require('@/MyClass').MyClass
})
```