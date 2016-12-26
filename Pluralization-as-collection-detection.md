# pluralization as collection detection

Please note that using pluralization to detect collections has several drawbacks compared to the default detection process that uses the '+' symbol:
- slower
- false negatives / positives
- internationalization

If you still want to use pluralization, you may use one of the following external library:

```
npm install inflection; // english
npm install pluralize; // english
npm install pluralize-fr; // french
npm install pluralize-es; // spanish
```

## Example with inflection:

```js
import inflection from 'inflection';

const treem = new Treem({
  detect: {
    collection: node => {
      return {
        check: node === inflection.pluralize(node),
        name: node
      }
    }
  }
});
``