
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