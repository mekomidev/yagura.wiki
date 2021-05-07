
# Concepts
## Event
> An **Event** is a simple, unique object representing a request and containing the data necessary to satisfy such request.

Ideally, it should be subclassed in order to provide parsing, validation, and means to respond to its request, for example by a `HttpRequestEvent`. See [`@yagura/http`](https://github.com/mekomidev/yagura-http/blob/develop/src/http.ts) for an example implementation

## Layer
> A **Layer** is an object containing the business logic to process Events.

Having received an Event, a Layer can do the following:
- **Consume** the Event, preventing it from reaching any other Layer; an Event is consumed when:
  - _It has been successfully processed_; the request has been responded to and needs no further processing
  - _It has been filtered out_; the Layer acted as a **filter** function, deciding the Event is not suitable for further processing

- **Return** or pass the Event to the next Layer
  - Layers can be used as middleware

The passing-through of Events through Layers is known as "**event flow**".

## Scaffold
> A **Scaffold** is an ordered set of Layers, collectively acting as a _pipeline_ for Events to pass through.

Various types of Scaffolds exist:
- `SeriesScaffold`: a simple sequential series of Layers, you'll encounter this one the most often
- `ParallelScaffold`: it accepts one Event, and has `n` layers process it simultaneously, outputting up to `n` processed versions of the initial Event
  - (coming soon) a `ParallelScaffold` also accepts an optional `reducer` layer, assuring that it outputs only one Event

### Advanced scaffolding
`Scaffold` is actually a subclass of `Layer`, meaning that **Scaffolds can be nested**, for example a SeriesScaffold can contain a ParallelScaffold, multiple of them, or vice-versa.

Here's a few examples where this can be useful.

TBD

## Service
> A `Service` is a utility class exposing additional functionality to Layers without affecting Event flow.

As a feature, Yagura offers service management. 

Services can also emit events to Yagura. A practical example could be a `HttpServer` service or `MQEmitter`.

### Registering a Service

More on that in the following subsection.

### Service proxy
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