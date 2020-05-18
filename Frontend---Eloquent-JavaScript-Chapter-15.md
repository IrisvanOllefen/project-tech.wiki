# Eloquent JavaScript Chapter 15

## Handling Events

### Event Handlers

Browsers allow us to register functions as handlers for specific events. This means the system can actively notify us and our code when an event occurs.
If you call the `addEventListener` method, an argument can be called.

### Events and DOM Nodes

If we look at the `onClick` attribute you can use in your HTML code, you can register only one handler per node. When you use the `addEventListener` method, you can add more numbers of handlers and this makes it safe to add multiple handlers on to the same element.
You can also remove them using `removeEventListener` which receives the same function value as `addEventListener`.

### Event Objects

The functions of event handlers get passed the event object, which is an argument. This holds more information about the event. This information that is stored in an event object is different for every type of event.

### Propagation

An event can propagate outward. This means it starts in the node where it happened and then moves outward to the parent nodes and all the way to the root of the document.
To stop this from happening, you can call `stopPropagation` if you do not want handlers further up from receiving the event.
You can also add a `target` property to make sure you added it to the right node, instead of something else.

### Default Actions

A lot of events have a default action they are associated with. JavaScript event handlers are called before the default behavior will start. To stop the default action to happen, you can use the `preventDefault` method. You can use these to implement your own keyboard shortcuts or even a context menu.

### Key Events

There are several key events that have to do with your keyboard.

* `"keydown"` gets fired when you press a key
* `"keyup"` gets fired when you release a key
* If you do not have a particular focus on a node, the `document.body` works as the target node of key events.

### Pointer Events

There are two ways that things point at screens, __mice__ and __touchscreens__

#### Mouse Clicks and Motion

There are a few things you can do with mouse clicks and motion.

* `"mousedown"` and `"mouseup"` are similar to `"keydown"` and `"keyup"`.
* When you have done a `"mouseup"` event, they basically fire a `"click"` event on the specific node that contained the press and release of a button.
* When you move the mouse pointer, a `"mousemove"` event gets fired.

#### Touch Events

There is a very obvious difference between a mouse and a touchscreen. This has to do with the fact that a mouse can not track fingers and that a mouse has different types of buttons. 

* If a finger touches a screen, there is a `"touchstart"` event. 
* If you move a finger, a `"touchmove"` event gets fired.
* When you stop touching a screen, a `"touched"` event will appear.

You can use the `preventDefault` method to override browser's default behaviour.

### Scroll Events

If an element is scrolled, the `"scroll"` event will be fired.

### Focus Events

The browser can fire a `"focus"` event when an element gains focus. And once an element loses it, it will receive the `"blur"` event.

### Load Event

Pages need to load every now and then. So, when a page finishes with loading, there is a `"load"` eent that fires. It does this on a window and a document body object. 
If you close the page or navigate away from it, there is a so called `"beforeunload"` event that gets fired. This prevents a user from losing work or closing a document by accident. 

### Events and Event Loop

Browser event handlers are scheduled and when an event occurs, they must wait for other things like scripts to finish running before they get a chance to run. This makes them behave like other asynchronous notifications.
This also means that if the event is busy doing other work, all other interactions on a page will get delayed until there is time to run them.
If you want to do work in the background, you can use web workers. A worker is a process in JavaScript that can run next to a main script, on its own timeline.

### Timers

There are multiple events that have to do with timers.

* `setTimeout` is a pretty basic timed function. It asks for a number of milliseconds and then runs a function after that time.
* When you cancel a function that you scheduled earlier, you can call `clearTimeout` on it.
* This also works with animations. `requestAnimationFrame` will return a value and if you call `cancelAnimationFrame` it work work just like `clearTimeout`

### Debouncing

there are events that can fire pretty fast, a lot of times in a row. It is not wrong to use these types of events, but you should be careful to make these types of things not too time-consuming so that the handler does not take up too much time. This can make a document start to feel slow.
If you need to do somethng nontrivial in a handler, you can use the `setTimeout`. But it is important that you do not do this too often. This is called debouncing an event.

### Source From
Haverbeke, M. (2018b). Eloquent JavaScript, 3rd Edition (3rd Edition). Amsterdam, Netherlands: Amsterdam University Press.