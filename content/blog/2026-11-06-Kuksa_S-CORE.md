+++
title = "Seamless, Safe Signal-to-Service Flow: Integrating Eclipse Kuksa Databroker with Eclipse S-CORE"
date = 2026-11-06
author = "Benjamin Lippelt / Eclipse Kuksa Team"
description = "A new Kuksa provider bridges Eclipse S-CORE's mw::com communication layer with the Eclipse Kuksa Databroker, enabling standardized COVESA VSS access and paving the way for safety-related workloads."
tags = ["S-CORE", "Databroker", "VSS", "Safety", "SDV"]
categories = ["use-cases"]
banner = "img/banners/2026-11-06-S-CORE-Banner.png"
+++

We are happy to share an important milestone in the Eclipse Software-Defined Vehicle (SDV) ecosystem: the integration of the **Eclipse Kuksa Databroker** with **Eclipse S-CORE**. The implementation has been done by members of the recently founded [Bharat Samanvaya SIG](https://eclipsesdv.org/news/new-sig-bharat-samanvaya-for-sdv/) in India.

By connecting these two open-source building blocks, we are taking a concrete step toward a standardized, modular, and safety-aware signal-to-service architecture in modern vehicles.

## Bridging Two SDV Worlds

To connect the vehicle's core runtime environment with higher-level vehicle services, we have developed a dedicated **Kuksa provider** that interfaces directly with Eclipse S-CORE’s `mw::com` communication layer.

Instead of relying on custom, proprietary glue code to move data from lower-level vehicle systems into the service layer, this provider acts as a native bridge:

* **Direct VSS Exposure for S-CORE Applications:** Applications running on Eclipse S-CORE can now expose vehicle data mapped to the **COVESA Vehicle Signal Specification (VSS)** directly to the Kuksa Databroker.
* **Foundation for Safety Workloads:** Integrating directly with `mw::com` is a critical architectural step toward supporting safety-related workloads on COVESA VSS signals within our overall system approach. It establishes a clear path for handling data flows where reliability and determinism matter.
* **Hardware Abstraction for Developers:** Application developers gain clean, standardized, high-level APIs via the Databroker without needing to deal with underlying transport specifics or low-level hardware dependencies.

## How It Works in Practice

In a typical deployment, an S-CORE application publishes or updates signal values through `mw::com`. The new Kuksa provider subscribes to these `mw::com` events/fields, translates the payloads according to the defined VSS data model, and feeds them into the Kuksa Databroker via its standard gRPC interface. 

From there, any authorized in-vehicle service, edge application, or cloud connector can consume or act upon those VSS signals using standard Kuksa client SDKs.

## Why This Matters for the SDV Ecosystem

Decoupling application logic from underlying E/E architectures and hardware platforms is one of the core promises of the Software-Defined Vehicle. By combining Eclipse S-CORE's deterministic communication capabilities with Eclipse Kuksa's standardized VSS data broker:

1. **Portability increases:** Vehicle applications built against VSS APIs remain independent of the underlying middleware transport.
2. **Safety is considered by design:** Rather than treating safety as an afterthought, bridging `mw::com` anchors the signal-to-service flow in an architecture built with safety requirements in mind.
3. **Faster iteration cycles:** OEMs, Tier-1 suppliers, and open-source developers can develop, test, and deploy new vehicle features faster—ready for continuous Over-the-Air (OTA) updates.

## Get Involved

Want to try out the integration or contribute to the codebase? 

* Explore the provider implementation in the [Eclipse Kuksa GitHub Organization](https://github.com/eclipse-kuksa).
* Learn more about the core runtime in the [Eclipse S-CORE Project](https://projects.eclipse.org/projects/automotive.s-core).
* Join our community discussions and share your feedback via our [Kuksa Community Channels](https://eclipse-kuksa.github.io/kuksa-website/resources/).
