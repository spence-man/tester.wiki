## Debugging

### Wonolog

[Wonolog](https://github.com/inpsyde/Wonolog) is a logging package for WordPress (based off of [Monolog](https://github.com/Seldaek/monolog)). This package allows anything to be logged in a WordPress site. 
It is included in the `composer.json` file. Wonolog comes with an easy bootstrap routine and some out-of-the-box configurations that make it possible to have a working and effective logging system with zero effort.

The standard log path: `public/wp-content/wonolog`  
An MU plugin has been added for any custom configurations: `/public/wp-content/mu-plugins/wonolog_load.php`

The mu-plug

Automatically logged events include:

- PHP core notices, warnings and (fatal) errors;
- uncaught exceptions;
- WordPress errors and events (e.g., DB errors, HTTP API errors, wp_mail() errors, and 404 errors).

### Logging

The main hook to use for the scope is 'wonolog.log'. A bare-minimum example of logging with Wonolog could look like so:

    do_action( 'wonolog.log', 'Logged from wp-config.php' );

[See the Docs](https://github.com/inpsyde/Wonolog/tree/master/docs)

### WordPress Default Debug

WordPress comes with specific debug systems designed to simplify the process.
The following are meant only for local testing and staging installs. What is actually logged depends on the value of WP_DEBUG_LOG constant. When WP_DEBUG_LOG is set to true, Wonolog will log everything.
The default WordPress debug will log all errors, notices, and warnings to a file called `debug.log` in the wp-content directory.

| Command | Description |
| --- | --- |
| `define( 'WP_DEBUG', true );` | Enable WP_DEBUG mode |
| `define( 'WP_DEBUG_LOG', true );` | Enable Debug logging to `/wp-content/debug.log` |
| `define( 'WP_DEBUG_DISPLAY', false );` | Disable display of errors and warnings |
| `@ini_set( 'display_errors', 0 );` | // |
| `define( 'SCRIPT_DEBUG', true );` | Uses unminified versions of core JS and CSS files |