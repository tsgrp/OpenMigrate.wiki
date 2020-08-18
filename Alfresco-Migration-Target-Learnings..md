# TO DO

Versioning, Webscripts and Behaviour suppression
dynamic object model


# Alfresco Version Findings
## Noderef updates
* The object id on a document is maintained every time a doc is versioned, but only the most recent version has the ID
* Ex: workspace://SpacesStore/12345abcde;1.0 gets checked out and versioned. The new version becomes workspace://SpacesStore/12345abcde;2.0 and version 1 becomes version://version2Store/09876zxmcb
* TO DO: section on querying for old versions?

## Two Version Stores
* TO DO: Section on the differences between version/version2Store and workspace/Version2Store; migration source propsToSetUsingAlfrescoApiMap

## "Snapshot" on Creation
* No object type/aspect/property updates applied to an Alfresco document after its original creation actually matter once a newer version is created
* In other words, the records of previous versions only contain the properties that were on the node when it was first created
* Ex: version 1.0 is created as a cm:content document with a cm:title and cm:description, then it's type is specialized to demo:doc and some additional properties are added. Then it gets checked out and a 2.0 version is created. When reverting back to older versions, Alfresco provides only the properties that were stored originally (title and description), which we call the "snapshot" on creation.
* Updating properties on the working copy (before checkout or while checked out, but NOT after check in) - this paradigm is best practice as it allows the snapshots to contain an accurate record of the document after it is versioned again

# OM Alfresco Amp
## CreateNodeWithCustomNodeRefWebscript
* to do
## CheckOutWebscript
* Can be utilized to make certain updates for the next version that require Alfresco
** Object type specialization
** Adding/updating non-cmis properties
* Another benefit of using this webscript is it allows certain behaviors to be disabled if necessary (add example use case here)
## CheckInWebscript
*to do
## Disabling behaviors
* to do

# Dynamic Object Model
## Use Case
* A client prefers dynamic object model parsing over configuration of typeProperties/aspectProperties/aspectConditions in the project xml.
* Alfresco to Alfresco Migration migration
* This functionality can also likely be used for like-to-like migrations with identical object models from a different source
## Configuration
* See AlfrescoModelParserListener - configuration instructions included in the javadocs
* Note that this listener loads the entire Alfresco data dictionary (all type properties and aspect properties). Limit the properties that get applied through manual aspect condition configuration or use of applyAspectsFromSource in the MigrationTargetAlfrescoCMIS to apply only the aspects set on the node's "source_aspects" attribute.
