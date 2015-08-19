Controllers are the end point of every requests. They manipulate data inputs and update model states before returning a view filled with processed data.

## Controller
Controllers must be located in the controllers directory in order for the router to find it and to execute its code. Each controller files must contain only one controller class. A controller class must inherit from `Controller`.

### Naming convention
- A controller file name is made of a name followed by "controller" in a `lower_Case` fashion;
- File names are in lower case only;
- A controller class name is made of a name followed by "Controller" in a `PascalCased` fashion;

Per example, if you are writting a controller for user management you want to name "user".
The class name would be `UserController` then the file name would be `user_controller.php`

### Example
    class HomeController extends Controller{
	
        public function index(){
            $this->_view->set_title('Home');
            $this->_view->set_view('home/index');
		
            $this->_view->set_response_code(200);
            $this->_view->draw();
        }
    }

### Routes
Controllers and their actions are by default accessible via `controller/action`. Then you can append any number of parameter to the string. 

> **This behavior can be modified with the use of [routes](https://github.com/Youmy001/apine_framework/wiki/Routes).**

Per example, in the example project, there is a About page. Its action is in the home controller. Its default route is `home/about`. But there is a route implying the action should also be accessible via `about`.

## Actions
An action is a method in a Controller class. Its designed to take as an optional argument inputs from the user. Its name is by used by the router with the controller name to find and execute the action from the main execution.

    function action () {
        // Do Stuff
    }

### Fetch Inputs
In order to access to arguments from the query string or form data, you must specify one argument to you action method. The router returns an aggregate of the $_GET, $_POST and $_FILES super arrays whose passed through some pre-validation processes.

> **Please note that the $_GET, $_POST and $_FILES are reset by the router for security matters and are therefore useless**

GET arguments are accessible with numeric indexes. POST and FILES arguments are accessible with their field name as index just like in $_POST and $_FILES arrays.

#### Example
    $params[0] // GET Argument
    $params['username'] // POST or FILES Argument

### Sanitize Inputs
In order to sanitize inputs, it is recommended to use [`filter_var()`](http://php.net/manual/en/function.filter-var.php).

### Return a view
More information on how to use Views is available [here](https://github.com/Youmy001/apine_framework/wiki/views).

## Loading user modules (models)
Models put in the modules directory aren't loaded by default by the Framework for performances purpose so it is required to load these modules in order to be able to use them.

Loading is made with the `load_module()` function. The `load_module` function is able to load a directory and all of its sub-directories or a single file if needed. It is no recommended to use the default functions.

### Examples
    // If the loader can find the file or the directory in modules
    load_module("user"); // Loads every files and sub-directories in modules/user directory
    load_module("PHPMailer/autoload.php"); // Loads modules/PHPMailer/autoload.php
   
    // If the loader cannot find the file or the directroy in modules
    load_module("lib/xml"); // modules/lib/xml does not exist. Tries lib/xml
    load_module("view/default.php") // modules/view/default.php does not exist. Tries view/default.php