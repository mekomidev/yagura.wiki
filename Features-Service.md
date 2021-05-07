Yagura takes care of registering, listing and providing Services to its application.

You can also register multiple versions of the same Service, or override existing ones.  
More on this in the following section.


# Dynamic service management
- Register multiple services
- Register multiple versions of the same Service (by vendor)
- Override previously registered Service with another **at runtime**
- Request a specific version of a Service, or request a Proxy

This feature has the following use-cases:
- Zero-downtime maintenance/updates
- Easy implementation abstraction
- Better dependency decoupling (no need for a depender to have full knowledge of a specific implementation)
- 

For example, when your application depends on a Service and requires it to be always updated, it can download a new package at runtime and register the new version overriding the previous one **without having to restart the application** and **without disrupting execution**.  
The same can be used for debugging purposes.

## Vendors
Each Service can have multiple versions of itself registered.  
This is done by identifying a Service with two variables:

- "**Name**" (or base implementation, TBD): this is used to group services together
  - eg: `Logger`, `HttpServer`, `SQLConnection`, `WebSocketListener`
- "**Vendor**": a string used to identify specific variants of the same Service; it can correspond to a vendor's name, its version, both, or more
  - eg: `CompanyA`, `CompanyB`, `CompanyA-v2.0`, `SC3XRh6x`, etc.
  - Vendors `Yagura` and `Default` (or anything else starting with them) are reserved

## Proxy
The `Yagura` class offers a `getServiceProxy()` which instead of returning a Service object, returns a proxy to the Service instance of that type currently registered.

As a result, even if the Service gets overridden by another at runtime, you will automatically have access to the new one.

Example:
```typescript
const logger: LoggerService = this.yagura.getServiceProxy('Logger'); // returns an instance of DefaultLogger
logger.print("hello"); // -> "hello"
this.yagura.registerService(new UppercaseLogger());
logger.print("hello"); // -> "HELLO"
```

As you can see, no matter where from in the code a Service is overridden, as long as you've requested a proxy, you'll never need to manually ask Yagura for the latest version.