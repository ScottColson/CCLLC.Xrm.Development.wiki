Welcome to the CCLLC.Xrm.Development wiki!



This project provides a set of reusable and extensible components for creating plugins and workflow activities for Dynamics 365 CRM systems. 
<p>
The code is written in C# using VS2017 however many of the newer language features are not used to allow compatibility with VS2015. 
<p>
The solution produces the following assemblies which are also available via Nuget:<p>

- CCLLCIoCContianer. This is a very light and small inversion of control container that is compatible with sandboxed plugins and greatly simplifies making the base classes for plugins and workflow activities extensible.
  
  


- CCLLCTelemetry. This assembly provides the components need to capture telemetry information for logging in an external system. It is a lighter implementation of the Application Insights Core Sdk and all the componenets are fully compatible with sandboxed plugins.



- CCLLCXrmSdk. 



- CCLLCXrmWorkflow.




1. CCLLCXrmUtilities.








Telemetry 

