# Core Listeners
* **TranslateAttrListener** - This is the rosetta listener you need to configure. This helps you map a particular value to a corresponding value defined in a Rosetta. 
* **TikaMimeTypeGenerator** - This is a listener that looks at a filepath and figures out the mimetype of the document using Tika. It sets this mimetype on the node.
* **SkipNode** - Listener which skips the node if the criteria is not met.

# DCTM Source
* **Audit Loader** - If a client wants to preserve the audit trails from Documentum, this adds the audit trail to the node `DctmAuditLoader`

# DCTM Target

# AlfrescoCMIS Source

# AlfrescoCMIS Target
* **Audit Creator** - If audit trail exist as an attribute on the node, this adds the audit trail to the target node and migrates it in.`AlfrescoAuditCreator`

# FileSystem Source

# FileSystem Target

# OpenContent-Rest Target
* **OC Picklist Attribute Mapper** - Allows the user to utilize the OC picklist endpoint to set an attributes value on a migration node

# Solr Target

# FileSystem Excel Source