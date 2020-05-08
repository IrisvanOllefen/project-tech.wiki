# Backend - Exercise: Package

This was the first homework exercise from the backend course. It had everything to do with making your own boilerplate and adding more interesting things to our `package.json` and `index.js` files. Let me give you a walk through.

## Step 1
I created a boilerplate for the Node app I will be making. This means I started with a `package.json`. I added some basic information as seen below. 
``` json
{
 "name": "dating-website",
 "description": "a dating app feature made by me",
 "version": "1.0.0",
 "homepage": "https://github.com/IrisvanOllefen/project-tech",
 "author": "Iris van Ollefen (htttps://github.com/IrisvanOllefen)",
 "repository": "https://github.com/IrisvanOllefen/project-tech"
}
```

## Step 2
The second step was to look for an npm package that could be helpful for your job story, and then try it out in your index.js. I did not really have a job story yet, so I decided to go with a fairly popular package named `lodash`. This made me add the following code to my `package.json` file:
``` json
"dependencies": {
    "lodash": "^4.17.15"
}
```
I then added the following code to my `index.js` because the lodash website page mentioned it is useful. I did not write the following code:
``` javascript
// Load the full build.
var fullBuild = require('lodash');

// Load the core build.
var coreBuild = require('lodash/core');

// Load the FP build for immutable auto-curried iteratee-first data-last methods.
var fp = require('lodash/fp');

// Load method categories.
var array = require('lodash/array');
var object = require('lodash/fp/object');

// Cherry-pick methods for smaller browserify/rollup/webpack bundles.
var at = require('lodash/at');
var curryN = require('lodash/fp/curryN');
```
I also wanted to get more comfortable with using packages, so I also decided to download cowsay, a pretty fun package which does not particularly add a lot of effectivity to your website or application, but it's just funny.
Here is what it did to my `package.json` file:
``` json
"dependencies": {
    "cowsay": "^1.4.0",
    "lodash": "^4.17.15"
}
```
Then, to make it work with my `index.js` file, I added the following things in my code.
``` javascript
var cowsay = require("cowsay");

console.log(cowsay.say({
    text: "what does the cow say?",
    e: "oO",
    T: "U "
}));
```

## Step 3
To make the developer experience easier, I searched for a dev Dependencies. I picked `nodemon` because it came across as very useful. This added the following lines to my `package.json` file
``` json
"devDependencies": {
    "nodemon": "^2.0.3"
}
```

## Step 4
Last but not least, this exercise asked for me to add some scripts to my `package.json` file. The following three scripts are in my `package.json` file, I'll show them first and then give more explanation.
``` json
"scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js",
    "cow": "cowsay The cow has something to say..."
}
```

### The start script
This first one was basically a way for my to see in my terminal/console if it was working. Whenever I typed npm run start, it would have to run node and then run `index.js`. In that JavaScript file, I added a `console.log("Hello World")` so that I could see if it had actually worked, which it did since "Hello World" appeared in my terminal.

### The dev script
This script was also very effective to use. Nodemon is used to make development easier. It makes it possible to not have to continuously type commands every time you save the same file. It makes it possible for you to not have to type the run command every time you make a change. Since we wanted the `index.js` file to run, that is the file that we added behind it.

### The cow script
This script obviously belongs to the cowsay package that I installed. This is different from the piece of code that I added in the `index.js` file. Whenever you type `npm run cow` it will also return the cow. I thought it was interesting to try both of these ways to use the cowsay package.

## Questions to ask upon completion
There were a few questions to ask yourself after completion, so I thought it would be interesting to place my answers to those here too.

### 1: How does `require` work under the hood?
There is a simple and basic functionality that `require` has. It reads a JavaScript file, executes it, and then returns the `exports` object.**(1)**

### 2: What is the difference between `dependencies` and `devDependencies`?
The difference is that the second one, with `dev` in front of it, is meant for the development phase. This means dependencies that are used to make the development of an app or a website easier. Like how I used `nodemon`. This is not really needed for the people that will end up using the app or website, but for me, during the development and programming phases, it is very useful.

### 3: What are the differences between `global` and `local` dependencies?
There is an actual meaningful difference between these two. `local` packages are installed in the directory that is open when you run the install. They are put in the node_modules folder of that specific directory. A `global` package is different. Global packages are all put in the same place in your system, it does not matter where you run the install. **(2)**

### 4: What tasks can you run with `npm run scripts`?
`npm run scripts` are basically run commands from your scripts. These are located in your package.json file. An example, `npm start` usually runs your server file. What happens is that `npm` looks up your `scripts` inside of the `package.json` file. hen, when i finds the right script, it runs whatever is inside of it. **(3)** You can run a lot of different things with it, but it is mainly used to run your js files with.

**(1)** Node.js. (2011, August 26). What is require? Retrieved May 8, 2020, from https://nodejs.org/en/knowledge/getting-started/what-is-require/                        
**(2)** Copes, F. (2018, August 16). npm global or local packages. Retrieved May 8, 2020, from https://flaviocopes.com/npm-packages-local-global/                        
**(3)** Copes, F. (2018, August 16). npm global or local packages. Retrieved May 8, 2020, from https://flaviocopes.com/npm-packages-local-global/