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

## Lifecycle Tags
Tags are used to record state and health information about routing objects, in particular about `HostProxy` objects.

### The `state` tag
The `state` tag can have the following values:
* `active` - The object is running normally, and can be included in the rotation of a LoadBalancer object.
* `inactive` - The HostProxy has been deactivated via the Admin interface, and is not included in the rotation of a LoadBalancer object.
* `unreachable` - A HealthCheck service has determined that this HostProxy's downstream origin is not reachable. The object is not included in the rotation of a LoadBalancer.

The `state` tag is always present, and always has a value, on a HostProxy object.

If a HealthCheck service is configured on a HostProxy object, that object will start up in the `unreachable` state. It is the responsibility of the HealthCheck service to determine that the associated origin is reachable, and to change the HostProxy state to `active`.

If no HealthCheck service is configured on a HostProxy object, that object will start up in the `active` state.

A HealthCheck service may change the state tag value of a HostProxy object from `active` to `unreachable`, and from `unreachable` to `active`.

A request via the Admin interface can change the state tag value of a HostProxy object from either `active` or `unreachable` to `inactive`. If a HealthCheck service is configured, activating the object via the Admin interface will change the state from `inactive` to `unreachable`. If no HealthCheck service is configured, activating the object via the Admin interface will change the state from `inactive` to `active`.

### The `healthCheck` tag
The `healthCheck` tag is used by the HealthCheck service to record information about whether healthcheck probes are currently failing or succeeding via a HostProxy object. Probes that are failing on an active object, or succeeding on an unreachable object, can lead to a change in the `state` tag.

The tag's value has the format `on[;<condition>:<count>]`
* Where an object's state is `active` and the health probes are passing, or the state is `unreachable` and the probes are still failing, then the tag's value will just be `on`.
* Where an object's state is `active` but health probes are currently failing, then the tag's value will be `on;probes-FAIL:<count>`, where `<count>` is the number of consecutive failed probes. When this count reaches a configured threshold, the HealthCheck service will change the `state` tag to `unreachable`.
* Where an object's state is `unreachable` but health probes are currently succeeding, then the tag's value will be `on;probes-OK:<count>`, where `<count>` is the number of consecutive successful probes. When this count reaches a configured threshold, the HealthCheck service will change the `state` tag to `active`.

The tag is not present when health checking is not configured on an object.