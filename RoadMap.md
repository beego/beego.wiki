# RoadMap

[RoadMap Project](https://github.com/astaxie/beego/projects/4)

# Version:
## Version 1.x
We will keep maintaining 1.x version, which means that:

If users issue PR to fix bugs or support new features, we will review them and merge if acceptable, certainly, a new version will be released.

Some block issues will be fixed by our own if there are no new Bug fixes PR, but we will not introduce any new feature due to focus on v2 development.

We plan to stop maintaining the 1.x version when we release the v2 stable version. Currently, we expect to complete all refactoring works by the v2.1.0, which means at the date when v2.1.0 is released, we probably stop maintaining v1.x.

## Version 2.0.x (End of 2020)
These are compatible versions with 1.x.

The following works will be done in these versions:
1. Refactoring
2. Supporting new features, like metric, tracing, gRPC, new routing model...We implement those fantastic features to stimulate our users to upgrade to a new version of Beego.
3. We will continue releasing minor versions after we finish refactoring some parts of the framework.

### 2.0.0
Main four tasks in this version:

1. Refactoring existing interfaces to support context.Context and re-designing the mechanism of the web module's middleware..
2. Supporting observability middleware(log, tracing and metrics). Provide a default implementation based on Prometheus, opentracing. Currently thinking of using opentelemetry API to implements. More implementations from the community are much welcome.
3. Design new modularization API. The observability will be the first new module and an independent project. Designing a new modular APIs. We plan to support the observability middle as a plug-in & plug-out module.
4. Refactoring ORM module. Applying currently in-used ORM as the default implementation, providing the ability of adaptation to gorm(optional). 
### 2.0.1
1. Supporting gRPC.
2. Refactoring log module. Designing a new log API (or using open-source API) and extracting existing log module as default implementation. Implementations based on zap and logrus will be a provided tool. We expect modules to provide all error codes with an error code manual. More implementations from the community are much welcome.
3. Refactoring router module. Provide two default realizations: One with supporting complicated routes, like regex routes, the primary and main focus of this implementation is easy-to-use. Another realization is concentrating on high performance, but this may not support complicated routes. 

### 2.0.2-2.0.3
1. Refactoring other modules to be modular
2. Collecting all feedback from the community to decide supporting features in future.
### 2.0.4
Extracting all compatible purpose codes to a brand new project named beego-1.x-adapter.
## Version 2.1.x
In this phase, we consider it as the first major version after the refactoring. During the development of these versions, we will focus on following works:
1. Complete modular tasks to all modules:
    1. Beego: it is considered as a full set of default implementations to all modules. Keep it as simple as possible. For expert users, they could replace default implementation by their own realization.
    2. Modules: all modules are standalone projects. 
    3. Beego-1.x-adapter: for compatible works to Beego v1.x
2. Full completed cloud-native support: Beego will be capable of constructing a large-scale system based on HTTP or RPC. 
