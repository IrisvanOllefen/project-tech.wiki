# Project Tech - Technical Research

In this page I will compile all of the technical research I did for my application. I'll start with the basic tech stack and then get more in to details of several parts of the application.

## The Basic Tech Stack

### Runtime: NodeJS
Node.js is an open-source and cross-platform JavaScript Runtime Environment. It runs the V8 JS engine, which is also the core of Google Chrome. Node.js is run in a single process, it does not create a new thread of every request. It is very popular with millions of frontend developers. It gives developers a possibility to write server-side code in addition to client-side code without having to learn a new and different language. **(1)**

### Server: Express
Express is an application framework based on Node.js. It provides a set of features for applications by working as a server. It's simple to build applications because of the HTTP methods and middleware options available. **(2)**

### Database: MongoDB + Mongoose
MongoDB is a NoSQL-based database. It is scalable and flexible and works different from most databases since it is a NoSQL database, meaning you do not need to learn a new language (SQL) before you can work with it and understand the way it works.

MongoDB stores its data in JSON-like documents. This means its contents can vary from document to document. Data structures can be changed over time. The best thing is, MongoDB is free to use, which makes it accessible for basically everyone.

I did more research about different databases, and you can read it [here](https://github.com/IrisvanOllefen/project-tech/wiki/Backend---Database-Research)

## Code Editor Extensions
I've been using Visual Studio Code as my code editor for about a year now and I really enjoy using it. It has some good extensions so these are the ones I've had for a long time.

### Auto Close Tag & Auto Rename Tag
These are quite easy. The Auto Close Tag just automatically closes a tag you have written. Auto Rename Tag is also useful. It means that when you have a code piece like this: `<h2> This is a h2 heading </2>` and you want to change it to an h3, you only have to type it once and it automatically changes the other one too. This can save quite some time and is therefore pretty effective.

### Material Icon Theme
I like these icons a lot. They change the icons of your workspace files to the icons of the actual material/logo. For me, it makes files easier to find and also adds quite some organization to my workspace, especially when working with bigger directories with quite some files and folders inside.

![material icon theme](https://github.com/IrisvanOllefen/project-tech/blob/master/images/Schermafbeelding%202020-05-30%20om%2022.29.36.png)

[Material Icon Theme in Marketplace](https://marketplace.visualstudio.com/items?itemName=PKief.material-icon-theme)

### One Dark Pro
I have been using this theme for a little while now, and I prefer it over the standard dark themes VSCode offers. I find that the contrast of the standard themes is a little too much for me. The One Dark Pro theme has a little more grey in the background and the colored text/code lines makes a good contrast which is not too extreme.

![one dark pro theme](https://github.com/IrisvanOllefen/project-tech/blob/master/images/Schermafbeelding%202020-05-30%20om%2022.30.18.png)

[One Dark Pro Theme in Marketplace](https://marketplace.visualstudio.com/items?itemName=zhuangtongfa.Material-theme)

## Packages
As for packages I have installed quite a lot of them. They make working effective and help coding.

### devDependencies
I have a few developer dependencies that are especially helpful when actually working on my application.

#### ESLint
I have the linter ESLint installed. I actually did quite some research on linters in a different page in this wiki. If you want to read more in depth information, click [here](https://github.com/IrisvanOllefen/project-tech/wiki/Project-Tech---Linting-(Research)). But, to conclude why I picked ESLint, I first of all liked how you can install a package instead of having to copy-paste your code in to a web page. You can actually run ESLint as a part of your application to let it analyze your code, which will help you find problems.

[Official ESLint website](https://eslint.org/)
[npm page for ESLint](https://www.npmjs.com/package/eslint)

#### nodemon
nodemon is a package you can add to your dependencies and have running as a script in the background. It will automatically sense when you have made changes in your source and then automatically restart your server. It makes it easy to work with because you do not constantly have to refresh your server or re-run it, it just keeps on running whilst you make changes. 

I added it to my script object in my package.json so that I can just type `npm run dev` in to the terminal and it will work.

[nodemon website](https://nodemon.io/)
[nodemon page on npm](https://www.npmjs.com/package/nodemon)

#### prettier
Prettier is also a great package to have whilst working on your application. It is an opinionated code formatter which supports a lot of different languages, including JavaScript, hence why I use it. It works very easy because you can press save and your code gets formatted. It saves time and makes working effective because you do not have to think about every single semicolon you put down.

[prettier website](https://prettier.io/)
[prettier on npm](https://www.npmjs.com/package/prettier)

### Dependencies
Besides dev dependencies, I also incorporated a few other dependencies. I already mentioned mongoose, and will also mention hbd/handlebars later on so that's why I don't include them in this list.

#### bodyParser
bodyParser makes life with things like forms easier. It is considered a body parsing middleware. It basically parses incoming request bodies in a middleware before your handlers. This makes them available under the req.body property. I have used it quite bit and like how it works.

[body-parser on npm](https://www.npmjs.com/package/body-parser)

#### express-sessions
Since I wanted to incorporate sessions in to my application, I downloaded a package which makes working with sessions possible and pretty simple. It works with cookies and you can simply access session data by using the property `req.session`.

[express-session on npm](https://www.npmjs.com/package/express-session)

## Templating Engines

For backend, I did a little bit of research about templating engines and really liked how Handlebars worked. I will probably need a templating engine in my project, so I'll use handlebars for this part of my code.
Here is a link to the page about handlebars I made for backend. [Research](https://github.com/IrisvanOllefen/project-tech/wiki/Backend-Exercise:-Templating)

**(1)** Contributors to Node.js. (n.d.). An Introduction to Node.js. Retrieved May 30, 2020, from https://nodejs.dev/learn                                          
**(2)** ExpressJS. (n.d.). Express - Node.js web application framework. Retrieved May 30, 2020, from https://expressjs.com/