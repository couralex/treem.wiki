```js
const movies = [{
  name: 'Rogue one',
  '+actors.firstName': 'Felicity',
}, {
  name: 'Rogue one',
  '+actors.firstName': 'Diego',
}, {
  name: 'Star Wars: The Force Awakens',
  '+actors.firstName': 'Harrison',
  '+actors.lastName': 'Ford'
}, {
  name: 'Star Wars: The Force Awakens',
  '+actors.firstName': 'Daisy',
}];
```
Here some actors don't have a last name. The header options must be provided with all the aliases (even if it's redundant) :

```js
const treem = new Treem({
  headers: {
    'name': 'name',
    '+actors.firstName': '+actors.firstName',
    '+actors.lastName': '+actors.lastName'
  }
});
```