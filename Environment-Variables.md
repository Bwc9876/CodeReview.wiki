This page outlines what each environment variable is used for.  
  

- DEV_STAGE: The current stage of development options are: Dev, Prod, and GH-ACTIONS
- PRODUCTION_HOST: The host name to use in the production environment
- SECRET_KEY: Key to use in production as the Django secret key
- STATIC_DIR: A path to the directory to collect static files to
- EMAIL_HOST: The email server host we're connecting to
- EMAIL_USER: The email we'll use to send notifications, this should be the **full** email address
- EMAIL_PASS: The password to use for the email
- EMAIL_DOMAIN: The domain to use when generating student emails
- EMAIL_ADMIN_DOMAIN: The domain to use when generating instructor emails
- DB_HOST: The host for the database we'll use (MySQL)
- DB_USERNAME: The name for the DB we'll use
- DB_PASS: The password for the DB we'll use
- LDAP_URL: The URL of the ActiveDirectory Server we want to use for auth
- LDAP_DOMAIN: The domain to use when logging users in
- LDAP_BASE_CONTEXT: The base context to use when searching for users