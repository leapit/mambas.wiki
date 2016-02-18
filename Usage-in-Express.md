## Make a folder

`mkdir example`

`cd example`

## Install express generator(if you never installed it)

`npm install -g express-generator`

## Generator your express app,simply:

`express`

## Install express npm

`npm install`

## Copy analysis to example folder

`cp -r ./some-path/analysis ./example/analysis`

## Install npm for analysis

`cd ./analysis`
`npm install`


## Add code in app.js (about line 26)

```
var opts = {
    persistence: {
        url: 'mongodb://localhost:27017/analysis',
        mongo: {},
        reports: 'reports',
        logs:'logs'
    },
    ipdata : {
        city: './ipdata/GeoLite2-City.mmdb'
    }
};

app.use(analysis(opts));

```

## Record analysis in routes(e.g. ./routes/index.js)
```
var express = require('express');
var router = express.Router();
/* GET home page. */
router.get('/', function(req, res, next) {

  req.record('index',{"custorm":"here"})

  res.render('index', { title: 'Express' });
});

module.exports = router;
```