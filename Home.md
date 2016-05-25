# Usage
You can get icon character list easily.
```javascript
var _ = require('lodash');
var faIconChars = require('font-awesome-icon-chars');

var icons = faIconChars().icons // You will get all icon character list as JSON.
var faGlass = _.find(icons, ['id', 'glass']); // { id: 'glass', unicode: 'f000' }
console.log(faGlass.id); // glass
console.log(faGlass.unicode); // f000
```

If you want to parse unicode string code to **real unicode character**, you can use [`String.fromCharCode`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/fromCharCode).
```javascript
var faGlassChar = String.fromCharCode(parseInt('0x' + faGlass.unicode, 16)); //  == '\uf000'
```