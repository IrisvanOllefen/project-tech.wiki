# Backend Playground - Workshopper

I did some exercises from the Workshopper about Express. Here are the exercises I made.

## Hello World!
``` javascript
const express = require('express')
const app = express()
app.get('/home', function (req, res) {
    res.end('Hello World!')
})
app.listen(process.argv[2])
```

## Static
``` javascript
const express = require("express");
const app = express();


app.use(express.static(process.argv[3] || path.join(__dirname, "public")));
app.use(express.static("public"));

app.listen(process.argv[2]);
```

## Pug
``` javascript
const express = require("express");
const app = express();
const path = require("path");

// specify the path to the template files in the folder templates
app.set("views", path.join(__dirname, "template"));

// to tell express.js what template engine to use
app.set("view engine", "pug");

// // this function accepts a template name and data called locals
// res.render("index", { date: new Date().toDateString() });

app.get("/home", function (req, res) {
  // this function accepts a template name and data called locals
  res.render("index", { date: new Date().toDateString() });
});
app.listen(process.argv[2]);
```

## Good Old Form
``` javascript
var express = require("express");
var bodyparser = require("body-parser");
var app = express();

app.use(bodyparser.urlencoded({ extended: false }));

app.post("/form", function (req, res) {
  res.end(req.body.str.split("").reverse().join(""));
});

app.listen(process.argv[2]);
```

## Stylish CSS
``` javascript
const express = require("express");
const app = express();
var path = require("path");

app.use(require("stylus").middleware(path.join(__dirname, "public")));

app.get("/home", function (req, res) {
  res.end("Hello World!");
});

app.use(express.static(process.argv[3]));

app.listen(process.argv[2]);
```