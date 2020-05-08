# Backend Exercise: Serve

This was the second part of the homework for the first week of our backend course. It was interesting, and also quite fun to experiment with Express. I made my first server! Here is a walk through of what I did.

## Step 1
I created a couple of different routes in my `js` file, here is the bit of code I used to make up a couple of different routes:
``` javascript
app.get('/', function (req, res) {
    res.send("Hello world")
});

app.get('/about', function (req, res) {
    res.send("About Page")
});

app.get('/contact', function (req, res) {
    res.send("Contact Page")
});
```

## Step 2
Then I also added a 404 Not Found page for the routes that did not exist. I did this with the following code:
``` javascript
app.use(function (req, res, next) {
    res.status(404).send('Not Found');
});
```

## Step 3
The last step of this exercise for the homework was to add a few static files, so I decided to add a CSS file and cute picture of a kitten. This is the little bit of JavaScript code I used to make that possible:
``` javascript
app.use(express.static('public'));
```
I made this possible by creating a folder inside of the folder I had that JS file in. I called this one public, and inside that I had the picture of a kitten and I also added another folder named CSS with a CSS file inside. This was fairly easy to do.

## Questions to ask upon completion
There were two questions to ask yourself after the completion 

### How does the `app instance` work? What makes it possible you can do things like `app.get` or `app.listen`?

### What are the `req` and `res` parameters?

