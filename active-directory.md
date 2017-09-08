## Active Directory

Chapman Active Directory services will be managed with through the WordPress plugin [Next Active Directory Integration](https://wordpress.org/plugins/next-active-directory-integration/). This plugin allows WordPress to authenticate, authorize, create and update users against Microsoft Active Directory. 

Chapman users can log in with their **Chapman Network ID** on the staging server `https://chappress-staging.chapman.edu/`.

The plugin is located at: `/content/plugins/next-active-directory-integration`

The `wp-content` directory is symlinked to the `/content` at the root of project.
    /public/
      /wp-content --> ../content

 
**Requirements**
- Next ADI Version: 2.0.14
- PHP >= 5.6
- LDAP support
- OpenSSL Support for TLS (recommended)