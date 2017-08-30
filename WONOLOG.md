- Wonolog (1.0.0)

***







## Debugging

### Wonolog

[Wonolog](https://github.com/inpsyde/Wonolog) is a [Monolog](https://github.com/Seldaek/monolog)-based logging package for WordPress. This package allows anything to be logged in a WordPress site. 

It is included in the `composer.json` file.  
Run `composer update` if package is not installed.

### Intro

Wonolog comes with an easy bootstrap routine and some out-of-the-box configurations that make it possible to have a working and effective logging system with zero effort. A


1. Run `composer update` if package is not installed.
1. ensure Composer autoload is loaded in wp-config.php or anytime before the 'muplugins_loaded' action is fired;
1. MU plugin that, at least, contains this code:


What is actually logged depends on the value of WP_DEBUG_LOG constant.
When WP_DEBUG_LOG is set to true, Wonolog will log everything.

"Automatically" logged events include:

- PHP core notices, warnings and (fatal) errors;
- uncaught exceptions;
- WordPress errors and events (e.g., DB errors, HTTP API errors, wp_mail() errors, and 404 errors).

**Log path:** public/wp-content/wonolog

### Logging

The main hook to use for the scope is 'wonolog.log'. A bare-minimum example of logging with Wonolog could look like so:

    do_action( 'wonolog.log', 'Logged from wp-config.php' );

A log can be customized with more information.The most important ones being the channel and the level of the log event.

```
do_action( 'wonolog.log', [
    'message' => 'Something happened.',
    'channel' => 'DEBUG',
    'level'   => 100,
    'context' => [],
] );
```

[See the Docs:](https://github.com/inpsyde/Wonolog/tree/master/docs)

### WordPress Default Debug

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