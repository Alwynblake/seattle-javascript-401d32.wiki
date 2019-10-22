## http basics
< https://code.tutsplus.com/tutorials/http-the-protocol-every-web-developer-must-know-part-1--net-31177

* HTTP stands for Hypertext Transfer Protocol. It's a stateless, application-layer protocol for communicating between distributed systems, and is the foundation of the modern web. It assumes very little about a particular system, and does not keep state between different message exchanges. The communication usually takes place over TCP/IP, but any reliable transport can be used. The default port for TCP/IP is 80, but other ports can also be used.

### URLs
*  URLs have a simple structure that consists of the following components:
*  Protocol, host, resource path & query.
*  URLs reveal the identity of the particular host with which we want to communicate, but the action that should be performed on the host is specified via HTTP verbs.

### Verbs
•	**GET**: fetch an existing resource. The URL contains all the necessary information the server needs to locate and return the resource.
•	**POST**: create a new resource. POST requests usually carry a payload that specifies the data for the new resource.
•	**PUT**: update an existing resource. The payload may contain the updated data for the resource.
•	**DELETE**: delete an existing resource.

* The above four verbs are the most popular, and most tools and frameworks explicitly expose these request verbs. PUT and DELETE are sometimes considered specialized versions of the POST verb, and they may be packaged as POST requests with the payload containing the exact action: create, update or delete.

### why swagger api documentation
< https://swagger.io/solutions/api-documentation/

•	The Swagger Specification, which was renamed to the OpenAPI Specification (OAS), after the Swagger team joined SmartBear and the specification was donated to the OpenAPI Initiative in 2015, has become the de factor standard for defining RESTful APIs.
•	The OAS contract describes what the API does, it’s request parameters and response objects, all without any indication of code implementation. Web services defined with OAS can communicate with each other irrespective of the language they’re built in, since OAS is language agnostic and machine readable.
