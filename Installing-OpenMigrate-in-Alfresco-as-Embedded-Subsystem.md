OpenMigrate is generally run standalone, but can also be embedded as an Alfresco subsystem. Depending on the scenario,
embedding OM as an Alfresco subsystem may have performance benefits, although it is harder to develop and debug than
standalone OM. The main differences are:

**Standalone OpenMigrate**
- Runs on separate JVM
- Two connection options
	- Remote Alfresco API
	- Bulk File System Import Tool
 
**Embedded OpenMigrate**
- Installable via AMP
- Runs within Alfresco JVM as an Alfresco subsystem 
- Connects to Alfresco using embedded Alfresco API