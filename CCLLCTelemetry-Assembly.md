The telemetry assembly is patterned after the ApplicationInsights-dotnet SDK implementation and much of the code is either a direct copy from similar classes in that repo or at a minimum inspired by work completed there.

Some key differences between this implementation and the ApplicationInsights-dotnet implementation include:
- Defined interfaces for all classes.

- 
### Interfaces
Interfaces are defined for all classes used in the CCLLCTelemetry Assembly. All interfaces are accessible from the CCLLC.Telemetry namespace.

For development organization, interfaces are seperated into the following areas:
* Client - All interfaces related to the telemetry client implementation.
* Context
* Data Contract
* Serialization
* Sink
