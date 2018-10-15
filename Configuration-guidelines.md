## DI Container configuration
* `config/services.{ext}` configuration for services and parameters for any environment.
* `config/services_{env}.{ext}` environment override for container configuration.

* `config/packages/*.{ext}` configuration for third party bundles.
* `config/packages/{env}/*.{ext}` environment override for thirdy party bundles.

* `config/routes.{ext}` configuration for application routes.
* `config/routes/*.{ext}` configuration for third party bundles routes.
* `config/routes/{env}/*.{ext}` environment override for third party bundles routes configuration.


`{env}` is the application environment and can assume the following values:
* **dev**
* **prod**
* **test**

`{ext}` is one of the supported configuration formats:
* **php**
* **xml**
* **yaml** or **yml**