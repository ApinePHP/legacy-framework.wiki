## How to Write Routes
Routes are written in the `routes.xml` file located at the root of the project's directory.
A route is represented by a `<route>` tag and has three childs nodes `<request>`, `<controller>` and `<action>`. Routes are used by the webapp but not by the API. 

### Attributes
- `args="true|false"` : **_Mandatory_** Does the router has to look for arguments in the query string;
- `argsnum=number` : *Optional* How many arguments are there in the query string. It is set to 1 per default;
- `method="GET|POST|DELETE|PUT"` : **_Mandatory_** Which request method does this route accept.

### Child nodes
- `<request>` : **_Mandatory_** A regular expression whose the router matches with the query string
- `<controller>` : **_Mandatory_** Destination controller name
- `<action>` : **_Mandatory_** Destination action name

### Example
    <route args="true" argsnum=1 method="GET">
        <request>/user/([0-9]+)</request>
        <controller>user</controller>
        <action>profile</action>
    </route>
This route refers to a request through the GET method with one argument in the query string and redirects to the profile action in the user controller.