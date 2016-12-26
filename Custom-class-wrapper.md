```js
class Model() {}

class ModelCollection() {
  constructor() {
    this._arr = [];
  }

  push(element) {
    this._arr.push(element);
  }
}

const treem = new Treem({
  wrap: {
    single: () => new Model(),
    collection: () => new ModelCollection()
  }
});
```
