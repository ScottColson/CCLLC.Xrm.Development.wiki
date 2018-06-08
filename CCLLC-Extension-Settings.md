The [[CCLLCXrmSdk Assembly]] expects the target CRM system to have an entity that stores configuration data in name value pairs. 

The CCLLC Extension Settings project provides a default implementation of this entity which includes support for encrypting values stored in the entity. To install this default Extension Setting entity please download and install the appropriate CRM solution from the CCLLC Extension Setting Project [Solutions Folder](https://github.com/ScottColson/CCLLC.Xrm.Development/tree/master/CCLLCExtensionSettings/Solutions). 

If you already have a similar entity in your CRM deployment consider [[overriding the ExtensionSettings implementation|Overriding Extension Settings Implementation]] to use your existing entity. 
