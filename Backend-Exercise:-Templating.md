# Backend Exercise: Templating

## Step 1: Try out a couple of templating engines
**Pug** - `pug.compile()` will compile the pug source code into a JavaScript function that takes a data object as an argument. When you call the resultant function with your data, it will return a string of HTML rendered with your data.
```javascript
// - template.pug
p #{name}'s Pug source code!
```
Pug also offers the `pug.render()` family of functions and those combine compiling and rendering in to one step. The template function will be re-compiled every time `render` is called.

**ejs** - EJS is a 'simple' templating engine that lets you generate HTML markup with plain JavaScript. No religiousness about how to organize things. 
```javascript
let ejs = require('ejs'),
    people = ['geddy', 'neil', 'alex'],
    html = ejs.render('<%= people.join(", "); %>', {people: people});
```
**Handlebars** - This templating engine provides the power necessary to let you build semantic templates effectively with no frustration. It compiles templates in to JavaScript functins. This makes template execution faster than other template engines.
```javascript
<p>{{firstname}} {{lastname}}</p>
```

## Step 2: Choose One
I will be choosing handlebars since it looks like the easiest and most understandable templating engine that I have come across during research.

## Step 3: Render dynamic data
I did multiple things, so here is an overview.

### One
I created an array consisting of names, and using math.random on that array in my new template returned a random name out of that list. I also used an age property which I also added a math.random to that went from 0 to 80, so you get a different age every time. Here is the code bit
``` javaScript
app.get("/", (req, res) => {
  // creating a new array with some names in it
  const newArray = ["Iris", "Tim", "Dennis", "Max"];
  // creating a new template which uses math.random to get one of the names out of the array, and also uses math.random to get an age between 0 and 80
  const newTemplate = template({
    name: newArray[Math.floor(Math.random() * newArray.length)],
    age: Math.floor(Math.random() * Math.floor(80)),
  });
  // afterwards sending back the new template
  res.send(newTemplate);
});
```

### Two
Using the parameter name, I simply returned whatever name was in the URL, on the page.
``` javascript
app.get("/name/:name", (req, res) => {
  // creating an array that simply returns the name you put behind the parameter
  const newTemplate = template({ name: req.params.name });
  res.send(newTemplate);
});
```

### Three 
I did the same with age, only then I added an array with too young and old enough. Then I created two variables and two templates, one for too young and one for old enough. Then, using an if statement, I could respond to the age with either too young or too old. Here's that piece of code:
``` javascript
app.get("/age/:age", (req, res) => {
  // creating an array with two options in it for either too young or old enough
  const leefTijd = ["Too Young", "Old Enough"];
  // creating a variable + template for if somebody is old enough
  const ageAllowed = template({
    age: req.params.age,
    toowhat: leefTijd[1],
  });
  // creating a variable + teplate for if somebody is not old enough
  const ageNotAllowed = template({
    age: req.params.age,
    toowhat: leefTijd[0],
  });
  // using an if else statement to decide when the program returns what
  if (req.params.age > 18) {
    res.send(ageAllowed);
  } else if (req.params.age < 18) {
    res.send(ageNotAllowed);
  }
});
```

### Four
I also found out that you can use multiple parameters in one URL, so I tried that out with a fairly simple bit of code:
``` javascript
app.get("/:name-:age", (req, res) => {
  // this simply returns the name and the age you gave up in the URL
  const newTemplate = template({ name: req.params.name, age: req.params.age });
  res.send(newTemplate);
});
```

## Step 4: Explore features of the templating engine
I did a little research on this and found out that the most popular and used features of handlebars are the following:

### The If Block
The if block helpers and other block helpers are identified with a `#` followed by the helper name. The `if` helper can be used to conditionally render a block. They will not render a block if the argument returns `false`, `undefined`, `null`, `""`, `0`, or `[]`. The way this if block is used is a little different than if statements in normal JavaScript.

### Custom Helpers
You can register a helper using the `Handlebars.registerHelper` method. After that it looks like a pretty 'normal' function.
Let's say the following is our template:
``` javascript
{{firstname}} {{loud lastname}}
```
And this is how we use the method and the function:
``` javascript
Handlebars.registerHelper('loud', function (aString) {
  return aString.toUpperCase()
}
```
### Reusable Partials
A partial is some HTML code which repeats itself and has a similar structure. If it was in the code base and it repeats itself, it can actually be broken up in to smaller partials. Basically, you can make a partial of HTML code which you can then include in other HTML files so you don't have to add all the HTML code to every HTML file that contains that partial.

## Ask yourself upon completion

### How does Express combine the data from the server with the templating?
I think the correct answer to this question would have to do with the fact that you can use the basic routing to work with the templating, since that is what I mainly used to add dynamic routing to my pages.
I think it can also work nicely with other methods and maybe Node.js packages.

### How do partials work? Can you set-up a folder structure for your component system?
Partials are basically recurring pieces of HTML code, that you make one time so you don't have to copy and paste the same piece of code in every file. This is convenient for things like a footer or a header. You can make a separate folder in your directory which contains all these partials, and then they are pretty easily to call out when needed.

## Additional Sources used
Express.js. (n.d.-b). Using template engines with Express. Retrieved May 16, 2020, from [https://expressjs.com/en/guide/using-template-engines.html](https://expressjs.com/en/guide/using-template-engines.html)                       
Vyas, A. (2019, August 13). Exploring Handlebars JS features! Retrieved May 16, 2020, from [https://www.botreetechnologies.com/blog/exploring-handlebars-js-features](https://www.botreetechnologies.com/blog/exploring-handlebars-js-features)                      
Handlebars Js. (n.d.). Introduction | Handlebars. Retrieved May 16, 2020, from [https://handlebarsjs.com/guide/#html-escaping](https://handlebarsjs.com/guide/#html-escaping)







