
The following diagram shows the data model of Service Catalog:

![Service Catalog Class Diagram](https://github.com/linksmart/service-catalog/wiki/figures/class-diagram.jpg)

The attributes are described below:

Catalog object consists of:

-   id: unique id of the catalog
-   description: a friendly name or description of the service
-   services: an array of Service objects
-   page: the current page in catalog
-   per_page: number of items in each page
-   total: total number of registered services

Service object consists of:

-   id: unique id of service
-   name:  [RFC6339](https://tools.ietf.org/html/rfc6335#section-5)  service name (e.g. _bms._tcp)
-   description: friendly name or description of a service
-   meta: a hash-map for optional meta-information
-   apis: a map of API names and URLs
-   docs: an array of Doc objects describing service documentations
-   ttl: time after which the service should be removed from the catalog, unless if it is updated within the timeframe.
-   created:  [RFC3339](https://www.ietf.org/rfc/rfc3339.txt)  time of service creation
-   updated:  [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) time in which the service was lastly updated
-   expires:  [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) time in which the service expires and is removed from the catalog (only if TTL is set)

Doc object consists of:

-   description: description of the external document
-   apis: an array listing APIs documented in this documentation
-   url: URL to the external document
-   type: the MIME type of the document (e.g. plain/text for wikis, application/openapi+json;version=2.0 for OpenAPI specs v2.0)

## HTTP API
Visit the [Swagger UI for the OpenAPI Specifications](https://linksmart.github.io/swagger-ui/dist/?url=https://raw.githubusercontent.com/linksmart/service-catalog/master/apidoc/swagger.json)

## MQTT API

Service catalog also supports MQTT for service registration and de-registration.

Service registration is similar to PUT method of REST API. Here, a service uses a pre-configured topic for publishing the message.

The will message of the registered service is used to de-register it from the catalog whenever the service disconnects.

For more information on configuration of MQTT topics for service registration and de-registration and examples, see the [Configuration](https://github.com/linksmart/service-catalog/wiki/Configuration) page.

###### Announcement over MQTT:

Service Catalog announces the service registration status via MQTT using retain messages.

The message topics follow following patterns:

`<topicPrefix >/< [RFC6339](https://tools.ietf.org/html/rfc6335#section-5) service name>/<service_id>/alive` : (Retained message) The body contains service description of alive service

`<topicPrefix >/< [RFC6339](https://tools.ietf.org/html/rfc6335#section-5) service name>/<service_id>/dead` : (Not retained message) The body contains service description of the 'dead' service


The retained messages are removed whenever service de-registers.

topicPrefix is configured as part of server configuration.

## Versioning

API version is based on [semver](https://semver.org/). The version is included as a parameter to the MIME type of all HTTP responses:

`application/json;version=X.X.X`