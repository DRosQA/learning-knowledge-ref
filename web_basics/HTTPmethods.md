see also [[REST_HTTPmethods]]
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
