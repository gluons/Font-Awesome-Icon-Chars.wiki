# Usage
You can get icon character list easily.
```javascript
const _ = require('lodash');
const faIconChars = require('font-awesome-icon-chars'); // You will get array of icon character.

let faGlass = _.find(faIconChars, ['id', 'glass']); // { id: 'glass', unicode: 'f000' }
console.log(faGlass.id); // glass
console.log(faGlass.unicode); // f000
```

If you want to parse unicode string code to **real unicode character**, you can use [`String.fromCharCode`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/fromCharCode).
```javascript
let faGlassChar = String.fromCharCode(parseInt('0x' + faGlass.unicode, 16)); //  == '\uf000'
```

[Try it](https://runkit.com/illuminator/font-awesome-icon-chars-sample)