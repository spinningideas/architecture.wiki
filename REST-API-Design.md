
## Background

- https://en.wikipedia.org/wiki/Roy_Fielding

- https://en.wikipedia.org/wiki/Representational_state_transfer

- https://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm

- https://twobithistory.org/2020/06/28/rest.html

## Core Principles

### Consistent

The API should be consistent in terminology and practice. This helps the API consumers create implementations that are supportable and more robust. Additionally consistency helps in trouble shooting as the API consumer can more easily reason about and depend on the behavior of the API.

### Approachable

Getting starting with consuming the API should be easy through documentation and use of predictable practices. The core use cases should be discover-able and intuitive.

### Dependable 

Breaking changes are more harmful  to an API consumers experience than are the benefits from new features and improvements. Do not make breaking changes.
Performance issues should not be present. Changes should be introduced via thorough review and careful justification against the trade-offs.

### Secure - Use HTTPS

Enable and use HTTPS and SSL as a transport so that the API is secure out of the gate and consumers are forced to deal with this immediately and always use this layer of data protection.

### Idiomatic

Use JSON - JSON is human-readable and relatively lightweight format that is platform agnostic. While JSON is very basic one can define a [JSON "schema"](https://json-schema.org/) to document the supported requests/responses using this format and emerging standards and tools are improving its usefulness. 

Use HTTP verbs and response codes as they form the basis of the web and its built in protocols

### Documented

One should document the API and make it easy for API consumers to find what they're looking for and allow creation of implementations via clear examples and interactive documentation for the requests and responses of the API. See https://www.openapis.org/ and https://swagger.io/specification/

- https://github.com/OAI/OpenAPI-Specification#the-openapi-specification

## Resources

The key principles of REST involve separating your API into resources. These resources are manipulated using HTTP requests where the method (GET, POST, PUT, PATCH, DELETE) has specific meaning.

In general a resource should be a noun that make sense from the perspective of the API consumer, not verbs. To be clear: a noun is a thing, a verb is what you do to it. Some of nouns would be person or product or a customer.

### Casing

Use lower case to avoid issues or confusion on API consumers caused by using mix of upper and lower case characters such as pascal or camel casing. 

### Plurality

There subject of plurality of naming resources is subjective and you should be consistent to avoid grammatical confusion for nouns as person (becomes people in plural form)

There are often more use cases for returning collections versus a single item and thus we should use plural form. Other parts of the underlying system such as database tables usually have more than one entry and are named to reflect that, so to be consistent with them, we should use the same plurality across the system. 

Example: 

/people - returns all people

/people/{id} - returns single person having given identifier

### Hierarchy

The presence of hierarchical objects can create issues in designs as it relates to providing the path of the endpoints that refer to nested resources. In order to reference hierarchical objects one should append the nested resource as the name of the path that comes after the parent resource.

For instance, if we want an endpoint to get the addresses for a person, we should append the /addresses path to the end of the /people path. 

Example: 

/people/{id}/addresses - returns all addresses for given person

/people/{id}/orders/{orderId}/products - returns all products for given persons order

## HTTP Method Usage

REST by design leverages the inherit HTTP methods GET, POST, PUT, and DELETE and there are additional verbs like PATCH that enable partial updates.

In order to reduce complexity and simplify what callers have to consider in terms of verbs used it can be helpful to use only GET, POST, PUT, and DELETE and document this decision for API consumers.

| HTTP Verb | Description | Usage |
|--|--|--|
| GET | Return data for resource  | Used to return data for one or more resources given inputs via url  |
| POST | Create or update resource or return data given additional inputs in request body or url | |
| PUT | Update resource fully | Update existing resource given inputs in request body or url |
| PATCH	| Partially update resource | Update subset of properties on existing resource given inputs in request body or url |
| DELETE | Remove resource | Remove the resource from system having identifiers provided in url |

See more: https://restfulapi.net/http-methods/

## HTTP Response Codes

There are a number of possible HTTP response codes but in general to keep it simple and reduce the logic needed on the consumers of the API its often helpful to standardize on the following 5 status codes and document this decision for API consumers.

| HTTP Code | Description | Usage |
|--|--|--|
| 200 | Success| Signals that given operation was successful |
| 300 | Redirect  | Signals that given operation requires making an additional request using response body content provided |
| 400 | Bad Request | Signals that operation was invalid from the client side |
| 404 | Not Found | Signals that resource requested was not found |
| 500 | Error | Signals that a non-recoverable error occurred on the server |

See more detailed info on possible set of codes: https://restfulapi.net/http-status-codes/

## Routing Structure

Routing pertains to the urls or endpoints for resources.

The topic of how to structure routes in REST APIs is complicated and subject to opinion.

In general one should leverage the Plurality and Hierarchy guidelines, strive to be consistent, and keep it simple.

Guidelines:

1) Use plural form 
2) Use lower case alphabetic and avoid special characters
3) Avoid use of operators in url (eg ? or ! or & or =)
4) Leverage hierarchical structure carefully
5) Avoid use of verbs (get, set, process) or RPC style naming (getPerson)
6) Only place identifiers in urls, if other things need to be passed use a POST and the body to provide such information (eg for searching or filtering or paging)

Examples: 

Given documented resources of people/addresses/orders/shipments

/people/{id}/addresses - returns all addresses for given person

/people/{id}/orders/{orderNumber}/shipments/{shipmentTrackingNumber}/addresses - returns addresses for shipments for given order (may be only one)

Avoid:

/deliveries/getDeliveries?{orderNumber}=### - returns all shipments for given order but uses HTTP verb in name, uses operator ? in url, does not refer to documented resources, and does not reference orders which is a parent in hierarchy of people -> orders -> shipments

### Real World Use Cases

What about use cases that don't fit into a simple resource and its basic CRUD operations?

This is where things can get complicated or opinionated and there are a number of approaches. Sometimes you really have no way to map the action on a resource to a sensible RESTful structure and NOT using a noun to name the route makes sense. You can restructure the request to appear like a field of a resource or treat it like a sub-resource with RESTful principles. 

Example #1 - Add/Remove:

There are sometimes use cases to add or remove something to a child collection of a resource - an example is use case to update the collection of "favorites" for a person to add or remove from this collection:

PUT /people/{id}/unfavorite and remove the favorite with DELETE /people/{id}/favorite.

Example #2 - Application Search:

There are sometimes concrete use cases for searching across a system or doing a multi-resource search that doesn't really make sense to be applied to a specific resource's endpoint. In this case, /search would make the most sense even though it isn't a resource. This is OK - just do what's right from the perspective of the API consumer, be consistent, and document things clearly to avoid confusion.

POST /search

{
  searchTerm:"Smith"
}

Example #3 - Resource Search:

There are sometimes concrete use cases to search a specific resource search. In this case, /person/search would make the most sense even though it isn't a resource. This is OK - just do what's right from the perspective of the API consumer, be consistent, and document things clearly to avoid confusion.

POST /people/search

{
  searchTerm:"Smith"
}

## Filtering/Searching, Paging, Sorting

### Filtering/Searching

Enable filtering and searching so that API consumers can find data.

### Paging

Paginate data so that the amount of data being returned is manageable and does not take up resources for too long by trying to get all the requested data at once (for performance and usability).

### Sorting

Provide sorting so that API consumers can control how the data is returned

When you combine a consistent approach to paging and searching and sorting you provide a great pattern for consumers to get data in a reasonable fashion that lowers issues with performance and usability.

Examples:

https://github.com/spinningideas/architecture/wiki/REST-API-Paging-Data

See More:

There are a number of approaches and opinions on paging and filtering and sorting:

- [wordpress REST API](https://developer.wordpress.org/rest-api/using-the-rest-api/pagination/)
- https://nordicapis.com/everything-you-need-to-know-about-api-pagination/
- [atlassian confluence](https://developer.atlassian.com/server/confluence/pagination-in-the-rest-api/)

## Breaking Changes

In general one should never make a change that would break implementation written by API consumers.

Breaking changes include:

- a change in the format of the response data (renaming or removing a property on object in response payload)
- a change in the response type (i.e. changing an integer to a float)
- removing any part of the API.

Breaking changes should always result in a change to the major version number for an API or content response type.

Non-breaking changes include:

- adding new endpoints
- new response data points are acceptable (however you MUST provide defaults for any new values for requests that create or update existing resources so that requests from API consumers that are not yet aware of the new properties can still call the endpoints and new or updated resource data points are set correctly)

It can be helpful to track the versions of APIs when changes are made to support customers who may be receiving cached versions of data or may be experiencing other API issues.

## Versioning 

In general one should strive to only make non breaking evolutionary changes however there are times when one needs to make significant changes and thus introduce a new version so callers can gracefully repoint to the new version as they are able without any breakages to their implementations.

- https://restfulapi.net/versioning/
- https://stripe.com/blog/api-versioning

### Route Based

Use route based versioning as it provides clarity to API Consumers which version they are calling and ensures that they must clearly opt in to new versions which contain breaking changes. In this approach API consumers provide the version in each request in a route segment at the top most level.

You can indicate clearly that the route segment is for versioning by prefixing value with at "v" (eg v1 for version 1 or v2 for version 2)

Example:

```
curl -H “Accepts-version: 1.0”
http://example.com/api/v1/people
```

### Custom Headers

REST APIs can also be versioned by providing custom headers with the version number included as a "Accepts-version" header.

The main difference between this approach and the route based one is that it doesn’t clutter the URI with versioning information however API consumers still need to provide a version in a header and thus requiring API Consumers to add custom headers is additional work for each request versus just adding a version segment to all requests.

Example:

Versioning through custom headers

```
curl -H “Accepts-version: 1.0”
http://example.com/api/people
```

## Guidelines

There are many guidelines produced by various large companies or projects that can serve as helpful references when you are considering what approaches you could like to adopt with any API you are creating or altering.

- [Google](https://google.aip.dev/)
- https://cloud.google.com/apis/design
- [Microsoft](https://github.com/microsoft/api-guidelines)
- [Azure SDK Guidelines](https://azure.github.io/azure-sdk/general_introduction.html)
- https://github.com/tlhunter/consumer-centric-api-design 
- https://github.com/tlhunter/consumer-centric-api-design/blob/master/pdf/Consumer-Centric%20API%20Design%20v0.4.0.pdf
- https://www.moesif.com/blog/api-guide/
- https://stackoverflow.blog/2020/03/02/best-practices-for-rest-api-design/
- https://r.bluethl.net/how-to-design-better-apis

## Reading

The topic of REST APIs and their design has quite a bit of history and discussion

https://www.amazon.com/REST-API-Design-Handbook-ebook/dp/B00890OBFI

https://www.manning.com/books/the-design-of-web-apis

https://www.manning.com/books/api-design-patterns

https://stripe.com/blog/idempotency

## Videos

- [How To Design A Good API and Why it Matters - 2007](https://www.youtube.com/watch?v=heh4OeB9A-c)
