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

-   [Service Registrator](https://github.com/linksmart/service-registrator)

## Development

-   [Component Diagram](https://github.com/linksmart/service-catalog/wiki/Component-Diagram)
-   [Service Catalog Go SDK](https://github.com/linksmart/service-catalog/wiki/SDK-in-Go)
-   [Service Catalog Java SDK](https://github.com/linksmart/service-catalog/wiki/SDK-in-Java)
-   [Program Profiling](https://github.com/linksmart/service-catalog/wiki/Program-Profiling)