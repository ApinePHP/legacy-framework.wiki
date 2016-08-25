The Cookie Helper allows to easily read and write browser cookies. It is a static class for easy access without manually creating instances everywhere. It has only two methods : one is used to read and the other is used to write. The class is part of the `Core` module;

## Example

    use Apine\Core\Cookie;
    use Apine\Application\Translator as ApineAppTranslator;
    
    $cookie = Cookie::get('language'); // Fetch the value of cookie named 'language'
                                            // The cookie does not exist yet
    
    if ($cookie == null) {
        // If the cookie does not exists
        // Create a new cookie
        $cookie = Cookie::set('language', ApineAppTranslator::language()->code);
    }