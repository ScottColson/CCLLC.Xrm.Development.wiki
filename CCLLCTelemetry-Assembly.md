Work In Progress.

The telemetry assembly is patterned after the ApplicationInsights-dotnet SDK implementation and much of the code is either a direct copy from similar classes in that repo or at a minimum inspired by work completed there.

Some key differences between this implementation and the ApplicationInsights-dotnet implementation include:
* Defined interfaces for all classes.
* Only supports the following subset of telemetry types: Trace, Event, Exception, Dependency, and Request. All other telemetry types have stubbed out interfaces but no implementation.
* Simplified the telemetry client implementation and moved telemetry creation to a separate factory class.
* Replaced the OperationHolder with a specific client implementation that provides a subset of the functionality in the telemetry client.
* No diagnostic logging for errors that occur in the telemetry system because this will not operate in a sandboxed process.
* No defined telemetry platform because this will not operate in a sandboxed process. This may be added in as a separate assembly in the future for non-sandboxed applications.

 
### Interfaces
Interfaces are defined for all classes used in the CCLLCTelemetry Assembly. All interfaces are accessible from the CCLLC.Telemetry namespace.

For development organization, interfaces are seperated into the following areas:
* Client - All interfaces related to the telemetry client implementation.
* Context
* Data Contract
* Serialization
* Sink
