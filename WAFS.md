# Introduction


## Mapstructure 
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
![diagrams](https://imgur.com/2evwatj.png)