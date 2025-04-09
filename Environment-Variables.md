# This page describes all of the (optional) environment variables 

The preferred configuration method is to use the config.yaml. However, environment variables are available for secrets and developer purposes.

Here is a list of variables:

 * `FILEBROWSER_ADMIN_PASSWORD`: applies to `auth.adminPassword`.
 * `FILEBROWSER_RECAPTCHA_SECRET`: applies to `auth.recaptcha.secret`.
 * `FILEBROWSER_ONLYOFFICE_SECRET`: applies to `integrations.office.secret`.
 * `FILEBROWSER_CONFIG`: used if valid and no config argument is provided to cli.
 * `FILEBROWSER_NO_EMBEDED`: only valid value is `true` , for developer purposes. Does not work with the binary release, but is required in docker releases.
