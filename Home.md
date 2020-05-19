Service Catalog is the entry point for web services. Its functionality mainly covers the discovery of available services, like brokers, gateways, and other services.

Service Catalog exposes a RESTful API for:

1.  Registering and updating Services – for services registering themselves to be available for service discovery (Supported via MQTT too)
2.  Browsing the Service Catalog entries – for applications and other clients discovering registered services
3.  Retrieving information about specific Services
4.  Filtering Services – for clients searching for services by known capabilities

The following diagram shows the flow of service metadata. Services that register themselves (Service1,4,6) can be discovered by other components within or beyond the local network.

![Service Catalog Teaser](https://github.com/linksmart/service-catalog/wiki/figures/teaser.jpg)

## Getting Started

-   [Deployment](https://github.com/linksmart/service-catalog/wiki/Deployment)
-   [Configuration](https://github.com/linksmart/service-catalog/wiki/Configuration)
-   [API Documentation](https://github.com/linksmart/service-catalog/wiki/API-Documentation)

## Related Tools

-   [Service Registrator](https://docs.linksmart.eu/display/SC/Service+Registrator)

## Development

-   [Component Diagram](https://github.com/linksmart/service-catalog/wiki/Component-Diagram)
-   [Service Catalog Go SDK](https://docs.linksmart.eu/display/SC/Service+Catalog+Go+SDK)
-   [Service Catalog Java SDK](https://docs.linksmart.eu/display/SC/Service+Catalog+Java+SDK)
-   [Program Profiling](https://docs.linksmart.eu/display/SC/Program+Profiling)