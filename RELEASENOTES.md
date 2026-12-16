### 0.17.20







feature: bundle civetweb C library sources and headers

* `civetweb.h` is now exposed by the library and pulled in through ``_MulleCivetWeb-provide.h``
* the civetweb C sources are compiled as part of the library





* Point the "Add" and "Install with mulle-sde" links to https://mulle-sde.github.io/

### 0.17.19



* Point the "Add" and "Install with mulle-sde" links to https://mulle-sde.github.io/

### 0.17.18



* Responses to a vanished client are now dropped silently instead of aborting the process during buffer flush/teardown
* failed writes now invalidate the connection so subsequent writes are harmless no-ops
* no crash for dead peers during autorelease pool drain

### 0.17.17


feature: conform MulleCivetWebServer to MulleObjCFuture protocol

* MulleCivetWebServer(Future) category now explicitly adopts \`< MulleObjCFuture \>`
* server instances can serve as futures/promises in async workflows
