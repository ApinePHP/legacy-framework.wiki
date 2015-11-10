The `ApineRequest` class is a object-oriented representation of the current http request and user inputs. It is used to get information about the current http request in a concise and comprehensible way. It acts as a facade for both PHP superarrays. It even manage some pre-validation on inputs.

## Usage Example
 
    if (!ApineRequest::is_api_call()) {
        if (!empty(ApineRequest::get()['request']) && ApineRequest::get()['request'] != '/') {
            $request = ApineRequest::get()['request'];
        } else {
            $request = '/index';
        }

        if (ApineRequest::is_get()) {
            // Do something if the HTTP verb is GET
        } else if (ApineRequest::is_post()) {
            // Do something else if the verb is POST
        }
    }