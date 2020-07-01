# Introduction

WAFS was probably the most helpful course that was giving. Here you start from the basic and no matter which route you choose you end up in a more structure life of coding.


## Map-structure 
Having a structure gives you more room to breathe, find you code faster and easier to navigate.
I've learned to always keep your stuff where it belongs otherwise you end up with a broken brain and tired eyes.
```css
| Meesterproef
     |-- README.md
     |-- server.js
         |-- src/
              |--scss
         |-- public/
              |--css
              |--js
              |--assets
         |-- routes
         |-- modules
         |-- views/
              |--partials
              |--pages

```

## Routing
Routing is becoming more clean each time I use it. It keeps my maps tidy and easier flow to go through.
My goal is to give a simple way of reading the code and how everything is supposed to flow.
```js
const home = require('./routes/home')
const medicine = require('./routes/medicine')
const upload = require('./routes/upload')

app
 .get('/', home)
 .get('/image-upload', upload.page)
 .get('/search', search)
```


```js
async function page (req, res) {
}
async function scan (req, res) {
}
module.exports = {
    page,
    scan
}

//or

module.exports = async (req,res) => {

}
```

## Diagrams
Diagrams made me help understand the path I am taking. Get rids of the most confusing parts of the code and clear up my mind a little bit.
![diagrams](https://imgur.com/2evwatj.png)