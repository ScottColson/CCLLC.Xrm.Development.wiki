Welcome to the CCLLC.Xrm.Development wiki!

This project provides a set of commonly used components for Dynamics 365 CRM plugins and workflow activities. 

Key design principles of this project are: Code to interfaces and Inversion of Control. This provides the most extensibility for code that inherits objects from the project.

The code is written in C# using VS2017 however many of the newer language features are not used to allow compatibility with VS2015. 

The solution produces the following assemblies which are also available via NuGet:

- [[CCLLCIoCContianer Assembly]]. This is a very lightweight inversion of control container implementation. It is used in both the [[CCLLCXrmSdk Assembly]] and the [[CCLLCXrmWorkflow Assembly]] to inject dependencies. Using a container simplifies maintenance and extensibility of these assemblies.
- [[CCLLCTelemetry Assembly]]. This assembly provides the components need to capture telemetry information for logging in an external system. It is a lighter implementation of the Application Insights Core Sdk and all the componenets are fully compatible with sandboxed plugins.



- [[CCLLCXrmSdk Assembly]]. 



- [[CCLLCXrmWorkflow Assembly]].




- [[CCLLCXrmUtilities Assembly]].



