The request manager is always trying to caught exceptions and to process it in a proper way.

But when it got out of the box, Errors & Exceptions are caught by `set_error_handler`, `set_exception_handler` and `register_shutdown_function`.<br>
Standard PHP Errors are caught by `set_error_handler` who convert it into an Exception and just throw it, to let the request catch it.<br>
Uncaught Exceptions are falling to `set_exception_handler`, it seems Orpheus did not capture the exception, so it probably means that Orpheus fails itself (it should only happen when we are working on it, never in production).<br>
There is some errors that PHP is not sending to `set_error_handler` so we are using `register_shutdown_function` as fallback, it may happen we compilation error, session errors and some plugin errors.<br>
These methods could detect environment to show a proper error page but they are used as ultimate fallback, Orpheus tries as much it can to let a controller handles the exception.<br>

When the request's controller failed and thrown an exception, the request manager uses the default controller to process it and differentiate UserExceptions than other Exceptions.<br>
By default, the default controller is `Orpheus\Controller\EmptyDefaultHttpController` but developers can change it using _default_http_controller_ configuration.

When an error occurs, Orpheus has 2 jobs: to log it and render a proper message.<br>
So fallback functions and DefaultController::processException method should do both, log it through `log_error()` and render a gentle message in production or render a full error report in development.
Rendering an error should always be using a Controller, Orpheus should always try to find a Controller to process an exception but in case it could not, Orpheus has fallback solutions.

UserExceptions are considered as error for user & non-fatal, so they are not logged. In classic HTTP HTML rendering, developer's code should catch UserException and process it to render an in-app error message.