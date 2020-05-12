# Backend Theory Week 2

## Article about the difference between Frontend and Backend

> "I realized I had problems learning backend because I thought Frontend and Backend were the same - they were just code. That is a big mistake"

There is indeed a difference between the two.

### Frontend is about Perception

If you are building with frontend, you probably care about how users perceive what we have build. Questions can be asked about it's appearance, if it accessible and if it is user-friendly.

Sometimes it is also about adding more experiences to a page with things like videos, animations or color themes.

It's almost possible to say that when building frontend, we think about our users, and then we build for them.

### Backend is about Communication

The layer between the frontend and the database is the backend. This means it is basically the part where you would build an Express.app. This is the same with the layer between the frontend and an API you need to communicate with.

If you work out your backend correctly, people will not be able to see it, so it is very different from frontend, where people will see your work no matter what.

Questions that you can ask yourself whilst working on the backend is information about the communication from frontend to backend, from backend to frontend, the exchanged information between the information you get from a database or an API, and much more.

### Basically, there is a difference in mental models.

#### Source

Liew, Z. (2019, July 24). Frontend vs Backend. Retrieved May 12, 2020, from [https://zellwk.com/blog/frontend-vs-backend/](https://zellwk.com/blog/frontend-vs-backend/)

## A Video About `request` and `response`

### The Browser

The browser needs to ask for things at the server. And the server than returns things. This makes the browser send out the `__request__` and the server return the `__response__`.

### HTTP

HTTP stands for a protocol. This protocol is used when there is communication needed between the browser and the server. To get information with the HTTP, you need a URL. This is a reference to the file that you need.

### So,

The client is usually a user agent, a lot of the times this is a web browser. And the client is the one sending a request.
The server is connected to one or more machines and is always waiting to get a request. Once the machines get a request, they send back a response.

#### Source

de Vries, D. (2020, January 16). be() - request & response. Retrieved May 12, 2020, from [https://www.youtube.com/watch?v=IRQd5DZRRvg](https://www.youtube.com/watch?v=IRQd5DZRRvg)
