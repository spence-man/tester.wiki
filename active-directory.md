

Chapman Active Directory services will be managed with through the WordPress plugin [Next Active Directory Integration](https://wordpress.org/plugins/next-active-directory-integration/). Next Active Directory Integration allows WordPress to authenticate, authorize, create and update users against Microsoft Active Directory. 


Chapman users can log in with their Chapman Network ID on the staging server `https://chappress-staging.chapman.edu/`.


The WP core files are stored in `public` and the content directory is linked to `/content`. On deployment machines, user uploads are symlinked to outside of the repository.

/public/
      /wp-admin
      /wp-includes
      /wp-content --> ../content

 
Requirements

Next ADI Version: 2.0.14
PHP >= 5.6
LDAP support
OpenSSL Support for TLS (recommended)