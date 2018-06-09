**Work In Progress.**

The telemetry assembly is patterned after the ApplicationInsights-dotnet SDK implementation and much of the code is either a direct copy from similar classes in that repo or at a minimum inspired by work completed there.

Some key differences between this implementation and the ApplicationInsights-dotnet implementation include:
* Defined interfaces for all classes.
* Only supports the following subset of telemetry types: Trace, Event, Exception, Dependency, and Request. All other telemetry types have stubbed out interfaces but no implementation.
* Simplified telemetry client implementation with a seperate factory class to create required telemetry items.
* Reworked implementation for operational telemetry including and operational telemetry client that provides a subset of the functionality in the primary telemetry client.
* Elimiated diagnostic logging for errors that occur in the telemetry system because sandboxed processes cannot directly write to the event logs.
* Eliminated telemetry platform implementation because it relies on access to config files that are not available to sandboxed processes.

 
### Interfaces
Interfaces are defined for all classes used in the CCLLCTelemetry Assembly. All interfaces are accessible from the CCLLC.Telemetry namespace.

For the sake of organization, interfaces are seperated into the following areas:
* Client - All interfaces related to the telemetry client implementation.
* Context
* Data Contract
* Serialization
* Sink
