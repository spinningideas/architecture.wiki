
## Background

https://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm

## Core Principles

### Use HTTPS

Whenever possible enable and use HTTPS as a transport so that the API is secure out of the gate and consumers are forced to deal with this immediately.

### Use JSON 

JSON is a lightweight and human-readable format that also allows you to define a [JSON "schema"](https://json-schema.org/) to document the supported requests/responses. 

### Enable Documentation

We should document our API and make it easy for API consumers to find what they're looking for and make the requests and interactions that they need to get their work done. See https://www.openapis.org/ and https://swagger.io/specification/

- https://github.com/OAI/OpenAPI-Specification#the-openapi-specification

## Versioning 

- https://stripe.com/blog/api-versioning

## Routing Structure

## Http Method Usage

REST suggests you use HTTP methods like GET, POST, PUT, and DELETE.

## Guidelines

- [Google](https://google.aip.dev/)
- https://cloud.google.com/apis/design
- [Microsoft](https://github.com/microsoft/api-guidelines)
- https://github.com/tlhunter/consumer-centric-api-design 
   - https://github.com/tlhunter/consumer-centric-api-design/blob/master/pdf/Consumer-Centric%20API%20Design%20v0.4.0.pdf
- https://www.moesif.com/blog/api-guide/

## Reading

https://www.amazon.com/REST-API-Design-Handbook-ebook/dp/B00890OBFI

https://www.manning.com/books/the-design-of-web-apis

https://www.manning.com/books/api-design-patterns

https://stripe.com/blog/idempotency

## Videos

- [How To Design A Good API and Why it Matters - 2007](https://www.youtube.com/watch?v=heh4OeB9A-c)
