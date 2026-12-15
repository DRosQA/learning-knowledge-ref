A **message** is the mechanism used to exchange data between client and server via the HTTP protocol.
### Basic message structure
#### Start line
Defines which HTTP version is being used, and whenever it is a request or a response.
#### Header
Optional. List of `header fields` representing metadata about the message. Includes things like authorization, connection control, cache control, content descriptors etc. 
See also: https://en.wikipedia.org/wiki/List_of_HTTP_header_fields
#### Empty line
Marks the end of the header
#### Body
Optional data attached to the message. Must match the `Content-Type` header field. 

### Request
For requests, the **start line** defines the request method and target:
`<method> <request-target> <protocol>`
ex.
`GET /en-US/docs/Web/HTTP/Guides/Messages HTTP/1.1`

### Response
For responses, the **start line** informs about the basic result:
`<protocol> <status-code> <reason-phrase>`
ex.
`HTTP/1.1 400 Bad Request`
