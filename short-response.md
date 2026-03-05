# Short Response Questions

Answer each question below in your own words. Aim for 3–5 sentences per answer. Be specific — use the exact terms and concepts from the lesson.

Your responses will each be evaluated out of 6 points. You can earn 3 points for writing quality and 3 points for the accuracy and precision of the technical content per question.

---

## Question 1: Express vs `node:http`

Express is described as a framework that "wraps" `node:http`. What does that mean? Compare how you would handle a `GET /api/users` request in `node:http` versus in Express. What does Express do for you automatically that you had to write manually with `node:http`?

**Your answer here**:
Express "wraps" `node:http`, meaning it's a wrapper around the node http module and hides the boilerplate of handling requests and sending responses. In `node:http` you have to manually check the method and URL, set headers, and stringify the response. Express handles all that for you, so you just define a route and send the response in a few lines.


---

## Question 2: Endpoints, Controllers, and Middleware

What are **controllers** and **middleware** in Express? What are each responsible for and how do they work together to handle incoming requests?

**Your answer here**:
**Middleware** are functions that run on every request before it reaches the controllers. They handle things like parsing the request, modifying the response, and calling `next()` to pass movie it to the next middleware or controller. **Controllers** are functions that handle a specific route, responsible for parsing the request and sending back a response.
---

## Question 3: Query Strings and Route Parameters

How are **query strings** and **route parameters** similar? How are they different? In your answer, provide an example of when you would use each.

**Your answer here**:
**Query strings** and **route parameters** both are used to get data from the server. Query strings are used to filter or customize a response. They are appended to the URL after a `?` and separated by `&`. Route parameters are used for fetching details about a specific item and are defined directly in the URL path, like `/api/quotes/:id`."
---

## Question 4: Same-Origin Requests

For API fetch calls from a client-side application, explain the difference between fetching from endpoints with relative paths like `/api/quotes` and fetching from endpoints with a full URL like `https://dog.ceo/api/breeds/image/random`. Why do we not send a fetch using a url like `http://localhost:8080/api/quotes`?

**Your answer here**:
Relative path like `/api/quotes` are a direct request to the host that served the page. Full URLs like `https://dog.ceo/api/breeds/image/random` point to a different domain and need the full address written out. We avoid using `http://localhost:8080/api/quotes` because `localhost` refers to your own computer and won't work for other users accessing the application.