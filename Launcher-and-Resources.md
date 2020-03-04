# Terms

* **Device** - The hardware device running an operating system, capable of executing *enclaves*, connected to other *devices* using *GAPS channels*
* **Channel** - A communication mechanism between *enclaves*
* **GAPS channel** - A communication-channel trusted to span security domains across *devices*
* **Enclave** - A single executable unit running as a process on a *device*

# Approach

The goal of the tools being developed on the GAPS program is to make it as easy as possible to develop and deploy a secure, cross-domain application. This is achieved via the development of new hardware designed to provide the necessary guarantees for such an application as well as new tooling designed to make targeting this hardware easy.

In a GAPS application there will be multiple devices connected using GAPS channels. Each device will be running one or more enclaves. These enclaves will need to communicate with each other using channels that will need to be configured. Beyond channel configuration enclaves are likely to have other resources and parameters that will benefit from uniform configuration.

We provide run-time components in addition to compiler and linker extensions to make this development simpler.

# Components

## Launcher

The launcher executable processes a configuration file, spawns enclave processes, and provides resource initialization to the running enclaves.

The launcher is configured using a YAML file that details the enclaves and resources. *INSERT LINK TO YAML DEFINITION PAGE*

## Enclave runtime library

This library implements the client-side of the launcher RPC mechanism used to initialize enclave resources

## Enclave resource-type support libraries

The enclave runtime-library can be extended by linking in resource-type specific libraries.
For example this enables us to add support for the `libpirate` GAPS channel abstraction to our system as a separable component. Enclave developers will be able to add additional resource types via this expansion system. This ensures that the resource configuration system can manage application-specific resources uniformly without having to anticipate all needs.

# Resource RPC

Whether are startup or mid-execution, enclaves can request resources from the launcher via a unix domain socket shared and process spawn time.

Resources are enumerated and configured in the launcher YAML configuration file.

The launcher replies to the initialization request with a resource-specific binary blob as well as any file descriptors initialized by the launcher in support of that resource. This blob is then interpreted by the enclave-linked library for that resource type.

# Startup behavior

Resources are grouped by a resource type. Each of these resource types can be initialized by a library specific to that resource at startup. These libraries can also provide APIs for initializing resources after startup.

# Resource types

## LibPirate channels

LibPirate channels enable a uniform interface to communication between enclaves across different devices these can be configured using the launcher configuration file.

## Strings, Ints, Lists

The configuration file can be used for arbitrary key-value parameters allowing enclaves to completely rely on the launcher resource system for configuration and not need to duplicate configuration file support for each enclave.

## Files, Network sockets, Pipes

Enclaves could potentially be isolated both from the host system's network and operating system. Open file descriptors and network socket descriptors could be passed into a running enclave using the resource system.