This page outlines specific features and fixes that are scheduled or planned for given releases.

# Future
* Investigate HTTP/2 + HTTP/3 protocol integration
* Investigate possibility of merging `@marblejs/websockets` module with `@marblejs/messaging`
* CLI for scaffolding Marble.js apps [#109](https://github.com/marblejs/marble/issues/109)
* `@marblejs/testing` - out of the box support for Swagger spec generation
* `@marblejs/messaging` - NATS transport layer
* `@marblejs/messaging` - GRPC transport layer
* `@marblejs/messaging` - AMQP message broadcast (fanout exchange)
* `@marblejs/middleware-rate-limiter` - middleware for limiting concurrent requests
* `@marblejs/core/messaging/websockets` - customizable log levels

# 4.1 (not specified)
- [ ] `@marblejs/testing` - Messaging TestBed

# 4.0 (October 2021)
- [x] all - RxJS v7 support
- [x] `@marblejs/http` - dedicated HTTP module
- [x] `@marblejs/http` - headers normalization
- [x] `@marblejs/http` - eager loading of `HttpErrorEffect` and `HttpOutputEffect` 
- [x] `@marblejs-contrib`

# 3.4 (August 2020)
- [x] `@marblejs/messaging` - more detailed logs for event validation errors
- [x] `@marblejs/messaging` - customizable timeout option for `EventBus`
- [x] `@marblejs/core` - [derived context](https://github.com/marblejs/marble/pull/288)

# 3.3 (July 2020)
- [x] `@marblejs/core` - new Event builder
- [x] `@marblejs/messaging` - auto reject unhandled messages in message acknowledgement transport layers

# 3.2 (May/June 2020)
- [x] `@marblejs/testing` - dedicated testing module including HTTP TestBed

# 3.1 (April 2020)
- [x] `@marblejs/messaging` - official (non-beta) support for Redis transport layer
- [x] `@marblejs/websockets` - event stream handler for `createWebSocketServer` factory [#160](https://github.com/marblejs/marble/issues/160)

# 3.0 (March 2020)
- Official 3.0 release