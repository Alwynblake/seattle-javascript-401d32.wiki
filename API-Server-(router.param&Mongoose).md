## express router.param() middleware
>https://expressjs.com/en/4x/api.html#router.param

** router.param(name, callback)
•	Adds callback triggers to route parameters, where name is the name of the parameter and callback is the callback function. Although name is technically optional, using this method without it is deprecated starting with Express v4.11.0 (see below).
The parameters of the callback function are:
1.	req, the request object.
2.	res, the response object.
3.	next, indicating the next middleware function.
4.	The value of the name parameter.
5.	The name of the parameter
*Param callback functions are local to the router on which they are defined. They are not inherited by mounted apps or routers. Hence, param callbacks defined on router will be triggered only by route parameters defined on router routes.
*A param callback will be called only once in a request-response cycle, even if the parameter is matched in multiple routes.



## mongoose middleware
>https://mongoosejs.com/docs/middleware.html

Types of Middleware
Mongoose has 4 types of middleware: document middleware, model middleware, aggregate middleware, and query middleware. Document middleware is supported for the following document functions. In document middleware functions, this refers to the document.
•	validate

•	save

•	remove

•	updateOne

•	deleteOne

•	init (note: init hooks are synchronous)

Use Cases
Middleware are useful for atomizing model logic. Here are some other ideas:

•	complex validation

•	removing dependent documents (removing a user removes all his blogposts)

•	asynchronous defaults

•	asynchronous tasks that a certain action triggers
