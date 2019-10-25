## GrapthQL
* GraphQL is an open-source specification for data retrieval from server to client. It was originally developed internally by Facebook in 2012, and made publicly available in 2015. But what drove the need for yet another specification to fetch data from a server? It was the constantly growing adoption of mobile applications. Unlike desktop applications, mobile apps have to rely on limited resources, including network bandwidth, CPU power, and battery life.
* Generally, network applications use RESTful APIs to fetch data. But RESTful APIs have problems, such as over-fetching and under-fetching of data, that degrade mobile application performance. Over-fetching means there is data in the response that the client does not need, and gets thrown away; under-fetching implies that the client is not getting all the required data with one call to an endpoint, forcing the client to make multiple API requests. Both of these conditions are inefficient.
* GraphQL is a language that enables you to provide a complete and understandable description of the data in your API. Furthermore it gives clients the power to ask for exactly what they need and nothing more. 

•	GraphQL is declarative: Query responses are decided by the client rather than the server. A GraphQL query returns exactly what a client asks for and no more.

•	GraphQL is compositional: A GraphQL query itself is a hierarchical set of fields. The query is shaped just like the data it returns. It is a natural way for product engineers to describe data requirements.

•	GraphQL is strongly-typed: A GraphQL query can be ensured to be valid within a GraphQL type system at development time allowing the server to make guarantees about the response. 
