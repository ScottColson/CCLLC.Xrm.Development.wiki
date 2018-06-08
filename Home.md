This project provides a set of commonly used components for Dynamics 365 CRM plugins and workflow activities. The components included in this solution are compatible with Dynamics CRM version 8/9 and Dynamics 365 (CE).

Key design principles of this project are: Code to interfaces and Inversion of Control. This provides the most extensibility for code that inherits objects from the project.

The code is written in C# using VS2017 however many of the newer language features are not used to allow compatibility with VS2015. 

The solution produces the following assemblies which are also available via NuGet:

- [[CCLLCIoCContianer Assembly]]. A very lightweight inversion of control container implementation. It is used in both the [[CCLLCXrmSdk Assembly]] and the [[CCLLCXrmWorkflow Assembly]] to inject dependencies. Using a container simplifies maintenance and extensibility of these assemblies.

- [[CCLLCTelemetry Assembly]]. Provides the components needed to capture telemetry information for logging in an external system. It is a sandbox safe, implementation of a subset of the [Microsoft\Applicationinsights-dotnet Sdk](https://github.com/Microsoft/ApplicationInsights-dotnet). It is fully compatible with [Application Insights](https://azure.microsoft.com/en-us/services/application-insights/), but can also be extended to connect to custom telemetry system endpoints with alternate telemetry serialization schemes.
- [[CCLLCXrmSdk Assembly]]. Creates a standardized plugin development framework including standardized components for: encryption, configuration data access, data caching, and web requests. It also provides a standardized way to capture telemetry in [Application Insights](https://azure.microsoft.com/en-us/services/application-insights/) when desired. This assembly is dependent on the [[CCLLCIoCContianer Assembly]] and the [[CCLLCTelemetry Assembly]] as well as Microsoft.Xrm.Sdk (version 8.0.0.0 or newer.) 
- [[CCLLCXrmWorkflow Assembly]]. Extends the [[CCLLCXrmSdk Assembly]] to create a standardized workflow activity development framework with access to all the same components. This assembly is dependent on the [[CCLLCIoCContianer Assembly]], the [[CCLLCTelemetry Assembly]], and the [[CCLLCXrmSdk Assembly]] as well as Microsoft.Xrm.Sdk (version 8.0.0.0 or newer) and Microsoft.Xrm.Sdk.Workflow (version 8.0.0.0 and newer.) 
- [[CCLLCXrmUtilities Assembly]]. Provides additional reusable components for CRM plugin and workflow activity development. This assembly is dependent on the [[CCLLCXrmSdk Assembly]] as well as Microsoft.Xrm.Sdk (version 8.0.0.0 or newer.)



