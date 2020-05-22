# Backend - Theory Week 3

## Express - Using Middleware

Express does not have a lot of functionality on its own, it is actually just a series of middleware function calls. 

### What is a middleware function?
It is basically a function that has access to the request object `req` and the response object `res`.
It can also have access to the next middleware function in the application's request-response cycle. The next function is often denoted by a variable named `next`.

### What can a middleware function do?
* It can execute code
* It can make changes to either the request or the response object.
* It can end the request-response cycle.
* It can call the next middleware function in the stack.
There is something important about the last functionality though. Because if the current middleware function does not end the request-response cycle, it should always contain `next()` to pass control to the next middleware function.

### Different types of Middleware

First of all, you can load application-level and router-level middleware. And this can be done with an optional mount pack. But besides that you can also load a series of middleware function together, to create a sub-stack of the middleware system at a mount point.

#### Application-level middleware

This type of middleware can be bonded to the app object, like using `app.use()` or another HTTP method like `get`, `put`, or `post`.
These route handlers can enable you to define multiple routes for a path. You can also skip the rest of the middleware functions from a router middleware stack. When you call `next('route')`, you can pass control to the next route.

#### Router-level middleware

This type of middleware works very similar to how application-level middleware words. But it is bound to the instance of `express.Router()`. 
You can load these types of middleware by using `router.use()`. And, just like with application-level middleware, you can call `next('router')` to pass control back out of the router instance.

#### Error-handling middleware

There is one big difference between this type of middleware and the two above. Error-handling middleware always takes four arguments. It must provide four to identify as an error-handling middleware function, even if it does not even use the `next` object. You still need to specify it to maintain the signature.
These middleware functions have a specific signature like so: `(err, req, res, next)`.

#### Built-in middleware

There are three different built-in middleware functions that Express uses:
* express.static serves static assets like HTML files, images and more
* express.json parses incoming requests with JSON payloads.
* express.urlencoded parses incoming requests with URL-encoded payloads.

#### Third-party middleware

There are a lot of functionalities that you can add to your Express app. You can install them through Node.js and load them in to your app at the application or router level.