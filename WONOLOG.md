- Wonolog (1.0.0)

***


Log path: public/wp-content/wonolog

What is actually logged depends on the value of WP_DEBUG_LOG constant.
When WP_DEBUG_LOG is set to true, Wonolog will log everything.

"Automatically" logged events include:

- PHP core notices, warnings and (fatal) errors;
- uncaught exceptions;
- WordPress errors and events (e.g., DB errors, HTTP API errors, wp_mail() errors, and 404 errors).


## Debugging

WordPress comes with specific debug systems designed to simplify the process.
The following are meant only for local testing and staging installs.

The following code is already set in the `wp-config.php` file.
It will log all errors, notices, and warnings to a file called `debug.log` in the wp-content directory.
It will also hide the errors so they do not interrupt page generation.

<br/>

| Command | Description |
| --- | --- |
| `define( 'WP_DEBUG', true );` | Enable WP_DEBUG mode |
| `define( 'WP_DEBUG_LOG', true );` | Enable Debug logging to `/wp-content/debug.log` |
| `define( 'WP_DEBUG_DISPLAY', false );` | Disable display of errors and warnings |
| `@ini_set( 'display_errors', 0 );` | // |
| `define( 'SCRIPT_DEBUG', true );` | Uses unminified versions of core JS and CSS files |