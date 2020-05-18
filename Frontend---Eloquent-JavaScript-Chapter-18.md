# Eloquent JavaScript Chapter 18

## HTTP and Forms

### The Protocol

When you type a URL in to the browser address bar, a browser will look up that address on the server that is associated with the domain. Then, it tries to open a TCP connection to it on port 80, which is the default port for HTTP traffic.
This can look like the following line of code:

```javascript
GET /18_http.html HTTP/1.1
```

The first word, in this case GET, is the method of the request. There are multiple different methods:

- `GET` means that we want to get a specified resource.
- `DELETE` is common to use when you simplt want to delete a resource.
- `PUT` can be used to create or replace it.
- `POST` can be used to send information to it.

The next part is the path of the resource that this request applies to. The resource can be a file on a server. It can be anything that has the possibility to be transferred as if it is a file.

Then, after the resource path there is a line of the request mentions. In this case it is HTTP/1.1. This can indicate the version of the HTTP protocol that is being used.

The server will give a respone. This starts with the version as well. Then it is followed by the status of a response which is the three digit status code and also a readable string. Something like the following:

```javascript
HTTP/1.1 200 OK
```

After that first line, the response can be followed by headers. These are lines like `name: value` and those specify more details about the request or the response.
The last thing that will be sent comes after those headers. This consists of a blank line that is followed by a body. This contains data that is being sent. There are two methods of requests that do not send along data, those are `GET` and `DELETE`. The other two methods mentioned above, `POST` and `PUT` do send along data.

### Browsers and HTTP

Forms can be a part of HTML pages. Users can fill these out and after hitting the send button, the form is submitted and sent to a server. This basically means that the content of the fields is packed like a HTTP request and the browser navigates to the result of that request.

- If the `<form>` element uses the `GET` method, the information in the form is added like a `querystring` to the end of the `action` URL.
- When the `method` attribute is `POST`, the HTTP request that was made to submit the form can use that method to put that query string in to the body of the request, instead of in to the URL.

Whenever you are using a request that has no side effect ans simply asks for information, you should use the `GET` request. When you are dealing with a request that can change something on a server, you should use `POST`.

### Fetch

There is an interface called `fetch` through which browser JavaScript makes its HTTP requests.
If you call `fetch`, it will return a promise that can resolve a `Response` object. This object holds information about the server's response. This promise that gets returned will alwaus be resolved successfully, even if the server responds with an error code.

`fetch` requires the first argument to be a URL that is requested. If that URL does not start with HTTP or another protocol name, it will be treated as a relative. This means it is interpreted relative to that current document. If it starts with a slash, it will replace the current path, that is the part after the server name.

### HTTP Sandboxing

Scripts can make HTTP requests to other doman, but browsers protect us by disallowing scripts to do that.

### Appreciating HTTP

A very common model that gets used is caled the remote procedure call. This model lets communication follow patterns from normal function calls. The catch is that the function is running on a different machine.

You can also use another approach, that of building communication around thec oncept of resources and HTTP methods. This approach makes it easier to use features that HTTP provides.

### Security and HTTPS

Some actions that you do on the web are important and should be a secret. These are things like the password to your email account. A secure HTTP protocol has the same URL only has HTTPS instead of HTTP. This protocol makes it harder to read and tamper with. It also means that the client has to verify that the server is who it is claimed to be before there is any data that can get exchanged.

### Focus

Form field are one of the few elements in HTML documents that can get keyboard focus. This happens when they get clicked or activated. This makes them the currently active element and also the recipient of the keyboard input.

I mentioned in another summary of another chapter that these things can be managed when you use JavaScript's `focus` and `blur`. But some pages want a user to immediately interact with a form field. HTML provides the `autofocus` attribute, this produces a similar effect to the `focus` method.

### Disabled Fields

You can disable a form field using the `disabled` attribute.

### Text Fields

When we want information about the cursor and selection in the text, the `selectionStart` and `selectionEnd` properties of text fields can give this type of information.

There is also a `replaceSelection` function which can replace whatever part of a text field is selected at that moment, and then replace it with another word.

### Checkboxes and Radio Buttons

A checkbox has a `checked` property, which holds a Boolean value and can be extracted or changed.
Then there is also a radio button. This is similar to a checkbox only it is linked to other radio buttons with the same `name` attribute. This is so that only one of them gets to be active.

### Select Fields

These have some stuff in common with radio buttons. There is one difference, the appearance of these fields is determined by the browser you are using.
To make them look more like checkboxes, you can give them the `multiple` attribute, which allows users to select as much options as the user wants.

### File Fields

A file field usually consists of a button with a label. File fields can also support a `multiple` attribte, this makes it possible to select multiple files at the same time.
It can read a file from a disk, which can take time. This is why the interface must be asynchronous to avoid freezing the document.
You can read a file using the `FileReader` object. You can also register a `"load"` event handler for it, and calling a `readAsText` method. Once reading is finished, the reader has a `result` property that contains the file's content.

### Storing Data Client-Side

If you need your application to remember data in between sessions, you can not use JavaScript bindings, because those will get deleted every time you close the page. There is a `localStorage` object that can be used to store data. This one survives page reloads. It allows you to file names under string values.

### Source 
Haverbeke, M. (2018b). Eloquent JavaScript, 3rd Edition (3rd Edition). Amsterdam, Netherlands: Amsterdam University Press.