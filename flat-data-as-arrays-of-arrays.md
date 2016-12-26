```js
const movies = [
  ['Rogue one', 'Felicity', 'Jones'],
  ['Rogue one', 'Diego', 'Luna'],
  ['Star Wars: The Force Awakens', 'Harrison', 'Ford'],
  ['Star Wars: The Force Awakens', 'Daisy', 'Ridley']
];
```

In this case, the header option must be provided where each property is a numerical index : 

```js
const treem = new Treem({
  headers: {
    0: 'name',
    1: '+actors.firstName',
    2: '+actors.lastName'
  }
});
```