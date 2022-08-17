This is documentation of SauceNao.js.

# Quick start
Create an instance of the Sauce class and call find method.
```js
const {SauceNao} = require('saucenao.js');


const sauce = new SauceNao({
    api_key: 'your_api_key'
});

sauce.find({
    url: 'image_url'
}).then((data) => {
    console.log(data.result[0].header.similarity));
});
```