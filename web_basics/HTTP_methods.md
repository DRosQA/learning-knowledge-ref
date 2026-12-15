#### Sources
- https://restfulapi.net/http-methods/
- https://restful-api-design.readthedocs.io/en/latest/methods.html
- https://www.w3schools.in/restful-web-services/rest-methods/

### GET
* retrieve resources
* basic responses: 
    * 200 OK when resource found + the resource
    * 400 Bad Request when call was incorrect
    * 404 Not Found when resource missing
 * accepts URL parameters like ?page=1
 * safe (cannot interfere with data)
 * can call either collection or specific resource
 * example uses: pagination, navigation, user details display
 * no body, and if, server usually ignores it

  
### POST
* create new resources
* basic responses: 
    * 200 OK or (more often) 204 No Content when successful but won't return the resource
    * 201 Created when successful + the created resource
 * not safe (can interfere with data) - definitely needs security measures
 * calls a collection (target folder etc.)
 * try not to use POST for single resource (TODO: why?)
 * example uses: create user or item
 * passes new resource in body

### PUT
* update entire resource; swap for new
* basic responses: 
    * 201 Created when resource hadn't previously existed, but was created + the created resource
    * 200 OK or (more often) 204 No Content when successful but won't return the resource
    * 400 Bad Request when call is incorrect
    * 404 Not Found when resource missing
 * not safe (can interfere with data) - definitely needs security measures
 * calls a specific resource (by ID etc.)
 * 405 Method not allowed when used on a collection
 * example uses: update user or item 
 * passes new resource state in body

### DELETE
* remove resource
* basic responses:
    * 200 OK when successful
    * 202 Accepted when action was queued
    * 204 No Content when successfully deleted (and no further action is needed/awaiting)
    * 404 Not Found when resource missing
* not safe (can interfere with data) - definitely needs security measures
* calls a specific resource (by ID etc.)
* 405 Method not allowed when used on a collection
* example use: remove a user or item

### PATCH
* update partial resource (applies a delta diff)
* support not universal (IE8, PHP, Tomcat, Django missing support)
* basic responses: 
    * 201 Created when resource hadn't previously existed, but was created + the created resource
    * 200 OK or (more often) 204 No Content when successful but won't return the resource
    * 400 Bad Request when call is incorrect
    * 404 Not Found when resource missing
* not safe (can interfere with data) - definitely needs security measures
* calls a specific resource (by ID etc.)
* 405 Method not allowed when used on a collection
* example uses: update user or item

### POST vs PUT vs PATCH
| method | create new                             | edit | edit partial |
|--------|----------------------------------------|------|--------------|
| POST   | ✔️️                                     | ❌   | ❌           |
| PUT    | depends on implementation              | ✔️️   | ❌           |
| PATCH  | depends on implementation, not advised | ❌   | ✔️️           |
### HEAD
* GET but only requests the Headers
* example use: check before possibly GETting large quantities of data
* safe

### CONNECT
- establish an HTTP tunnel to a destination server
- if successful, blindly forward data in both directions until the tunnel is closed 

### QUERY
- very new!
- requests target to run a query operation within its own scope and return the result
- requests a read-only action, like GET, but sends (query) data, like POST
- doesn't expose the question in the URI like GET does, though, and thus isn't constrained by URI length
- can be repeated without problem (unlike POST)
- example use: when you are sending long or complicated requests like JSON or SQL

### TRACE
- performs a message loop-back test along the path to the target
- literally a ping checking if something exists
- oftentimes not implemented for security reasons, returns 405 Method Not Implemented then

### OPTIONS
- requests permitted communication options
- example use: check what methods are supported by target server
