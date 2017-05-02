## Definition

Representational State Transfer (REST) is an architectural style for web services that provides reliability, portability, visibility, modifiability, simplicity, scalability, and performance when operating within its constraints. The HTTP uses REST as its guiding architectural principle. The main idea behind REST is that there should be a stateless, separated relationship between a client and a server with a standardized set of verbs for communication. 

## Client-server

The first constraint requires that the server and client responsibilities are separated. This allows components to grow independently, making large scale projects more manageable. Additionally, the user interface becomes more portable across multiple systems and servers are easily scaled by simplifying their components. 

## Stateless

Stateless communication requires there to be no client session stored on the server. Cookie based Authentication violates this constraint by using sessionID’s. Requests themselves are required to contain all information needed for the server to process them while the state is maintained by the client.

## Cacheable

Server responses to client requests must state if they are cacheable or not in order to prevent the client from using invalid data for any other requests made on the server. This reduces redundant calls, improving performance and scalability.

## Layered system

In a layered system, the client can’t tell if it is connected directly to a server, or to a middle man. This allows for developers to implement load balancing and sharable caches, improving scalability.

## Uniform interface

A uniform interface is identified by possessing the following constraints. 

* Identification of resources: Server resources are conceptually separated from what is sent to the client. 

* Manipulation of resources through representations: A client can use a representation of a resource to effectively modify or delete that resource

* Self-descriptive messages: Messages should have enough information within them to know how to process them. (Fielding, 2000)
