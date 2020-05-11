# Eloquent JavaScript 

## Chapter 13 - JavaScript and the Browser

### Networks and the Internet
You can do all kinds of wondeful things with computers. Back in the 1950s, computer networks were used when you put cables between two or more computers. Afterwards, it was possible to send data back and forth through those cables.

But around the 1980s, they realized that connecting machines all over the planet should be better. The _internet_ was then developed, which was a network that made this possible. There are a lot of different styles of communication possible over a network, they are described with a _network protocol_. And most of those protocols are built on top of other protocols.

A well known protocol is a TCP. This stands for _Transmission Control Protocol_ and can make it possible for computers to start talking to other computers. But there is a catch. The one that is listening should be waiting and quiet so that other computers can start talking to it. A listening computer is called a _server_ and the connecting computer is called a _client_ nowadays.

### The Web

The _World Wide Web_ is a set of formats and protocols that allows us to visit web pages in our browser. It is not the same as the internet in it's whole. 

Every document that is on the web gets its own name, using a URL (_Uniform Resource Locator_).

Machines connect to the internet to get an IP address. This is a number that can be used to sent messages to a maching. But this is a long set of random numbers, which makes it difficult to remember. That is why there are possibilities to register domain names for a specific address, or more than one.

### HTML

HTML stands for _Hypertext Markup Language_ and is the document format that is used to create web pages. It contains text, tags and describes things like paragraphs, headings and links. It has a head and a body. The head has information about the document and the body is the document itself.

### HTML and JavaScript

To write JavaScript in HTML you can use the `<script>` tag, but if you want to include a bigger JavaScript file in your HTML, you can link it using a source and a URL. 
``` html
<h1>Tesiting Alert</h1>
<script src="code/hello.js"></script>
```

### In the Sandbox

The browser puts a limit to what JavaScript programs can actually do. Because it can be very dangerous. This is why a program environment can get isolated, and this is what we call _sandboxing_. It is a difficult subject, because you need to give the programs enough room to work, but also restrict them so they can not do dangerous things.

### Compatibility and the Browser Wars

Back in the earlier days, most users just used the most popular browser. This made it easy for websites to just create their website for that browser. This created huge compatibility issues. 

Around the 2000s, Mozilla Firefox, which is a not-for-profit offshoot from Netscape, tried to challenge Internet Explorer's position, because that was the most popular browser around that time. A little later, Google introduced Google Chrome and Apple released Safari, and those all gained popularity. This made four browsers the top players, and caused compatibility to become more important again.

## Chapter 14 - The Document Object Model

### Document Structure
There is a certain shape that the browser follows to represent how the document is built up from a certain shape. This means that each box has an object, and we can interact to find out things like what HTML tag is represented or which boxes have text inside. This representation is what we call the Document Object Model (DOM).

### Trees
If a data structure has a branching structure, no cycles and a single well-defined root, we call it a tree. And there are multiple ways to visualize a DOM tree.

### The Standard
The DOM was not designed for JavaScript, which is why numeric codes to represent node types and other parts of the DOM interface feel weird to do.

### Moving Through a Tree
Using just parent and child links can get difficult if you have lot of them. JavaScript gives a couple of properties that can help with this. `firstChild` and `lastChild` are two of those.

### Finding Elements
If you are looking for a specific node it can be helpful to use `getElementsByTagName`, `getElementById` or similarly `getElementsByClassName`.

### Changing the Document 
Nodes also have a `remove` method to remove nodes from their parents, just like an `appendChild` method which puts a node at the end of the children list. There is also the method `instertBefore` which adds a new first argument. And `replaceChild` replaces one with another.

### Creating Nodes
You can create a text node using the `document.createTextNode` method. You can also convert a collection in to an array by calling `Array.from`. You can do this if you want a solid collection of nodes instead of a live one.
If you want to create element nodes, you can do this with the `document.createElement` method. This one returns a new empty node from the tag name you give it.

### Layout
There are two different elements. The first one is a block element, which is an element that takes up an entire line of space, like a paragraph or a heading. The other one is an inline element, which stays inside the content that is surrounding it. These are elements like an emphasis or link. 

### Styling
If you use the `style` property, JavaScript can actually manipulate the style of an element. This property holds an object that has properties for all possible style properties.

### Query Selectors
Last but not least, `querySelectorAll` is a way to return ojects that are not live. This is different from a method like `getElementsByTagName`, which does return a live element. An object that is not live will not change when you change a document.

#### Source
Haverbeke, M. (2018). Eloquent JavaScript, 3rd Edition (Third Edition, Vol. 2018). Amsterdam, Netherlands: Amsterdam University Press.