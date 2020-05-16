# Backend Exercise: Query

## Step 1
For this exercise, I first used my terminal to copy the directory I used in my exercise-serve.

## Step 2
I played around with parameters, including this working bit of code.
``` javascript
// a GET method that works dynamic
// the :username can get any name as input
app.get("/users/:username", function (req, res) {
  console.log(req.params);
  // the req.params returns a string of the username which was entered in the route
  res.send(req.params);
});
```

## Step 3
I played around with a new route name and made sure my response was dynamic. I used the `__dirname` and learned what it was about, I also got more in to why `path` is important, and found it interesting. Here is the code for that piece.
``` javascript
// trying out a different type of route path by responding a txt file
app.get("/hello", function (req, res) {
  // creating the path variable
  // using __dirname to make the route dynamic, so I don't have to do /Users/.../.../
  const path = __dirname + "/hello-world.txt";
  res.sendFile(path);
});
```

## Directory
You can find the full directory and included files when you click [here](https://github.com/IrisvanOllefen/project-tech/tree/master/exercise-query)