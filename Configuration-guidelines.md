## DI Container configuration
Allow to configure application specific parameters and services. Is defined in the following files:
* `config/services.{ext}` is the main configuration file common to all environments.
* `config/services_{env}.{ext}` is the configuration file dedicated to a specific environment.

## Third party bundles
Configuration for third party bundles is defined at the following paths:
* `config/packages/*.{ext}`
* `config/packages/{env}/*.{ext}`

## Router
Application routing is configured here:
* `config/routes.{ext}` is the main configuration file for application routes.
* `config/routes/*.{ext}` common routing file for third party bundles.
* `config/routes/{env}/*.{ext}` environment specific routing file for third party bundles.

## Notes
`{env}` is the application environment and usually is one of:
* **dev**
* **prod**
* **test**

`{ext}` is one of the supported configuration formats:
* **php**
* **xml**
* **yaml** or **yml**