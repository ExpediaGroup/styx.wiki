## Problem Statement

Styx application routing model was originally designed around its origin [configuration file structure](https://github.com/HotelsDotCom/styx/blob/master/docs/user-guide/configure-origins.md), and was implemented as a (relatively) monolithic unit. The application engine relies on the `BackendService` and `Origin` objects serialised from the origins.yaml file.
 
This is rather restrictive:

  - The file format dictates path prefix routing. This is because each application requires a "path" attribute.
  - No additional traffic routing or shaping can happen after path prefix routing. 
  - The monolithic router does not compose that well with additional features.

To lift these restrictions, we implemented a new highly composable routing object model. Some of this early work is documented here: [Advanced Routing Configuration](https://github.com/HotelsDotCom/styx/blob/master/docs/user-guide/configure-advanced-routing.md).

As of writing (1.0.0.beta6 release) the routing object model is still experimental. Therefore Styx Core contains both the old monolithic application routing engine and the new routing object engine.

## New Routing Object Model

We have split the monolithic application router in small functional units, which we call "routing objects". Each routing object implements a standard interface (`HttpHandler`). The routing objects have a standard configuration format that supports composition and named references. They share the standard storage, creation, and lifecycle mechanism in Styx Core. The resulting system is highly extensible and flexible in face of change.

A routing object consist of:
- A unique name
- Set of tags
- Type
- Configuration (in yaml)

### Example

An old application router can be replicated with routing objects. Consider the following
topology:

```
      PathPrefixRouter 
              |                                       +--- HostProxy (tag: landing)
              |  "/"                                  |         
              +------------> LoadBalancingGroup ------+
              |                app: landing           |
              |                                       +--- HostProxy (tag: landing)
              |
              |
              |
              |  "/api/"
              +------------> LoadBalancingGroup ------+--- HostProxy (tag: apiServer)
                               app: apiServer         |
                                                      +--- HostProxy (tag: apiServer)

```

This can be built with following routing object configuration. 

```
httpPipeline:
    type: PathPrefixRouter
    config:
      routes:
        - { prefix: /, destination: landingApp }
        - { prefix: /api/, destination: apiServer }

routingObjects:
  landingApp:
    type: LoadBalancingGroup
    config:
      origins: landing

  apiServer:
    type: LoadBalancingGroup
    config:
      origins: apiServer

  landing01:
    type: HostProxy
    tags:
      - landing
    config:
      host: "remotehost01:443"

  landing02:
    type: HostProxy
    tags:
      - landing
    config:
      host: "remotehost02:443"

  apiServer01:
    type: HostProxy
    tags:
      - apiServer
    config:
      host: "remoteapihost01:443"

  apiServer02:
    type: HostProxy
    tags:
      - apiServer
    config:
      host: "remoteapihost02:443"

```

We have implemented a "backwards compatibility mode" allowing existing deployments to keep origins.yaml configuration with the new routing object engine (PR #458). It translates the origin file automatically in this routing object configuration.

