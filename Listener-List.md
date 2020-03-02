# Core Listeners
* **ConvertContentToPDFListener** - Converts the node's content to the PDF format using the ImageAssembler#imagesToPdf and sets the new content, name, extension and mimetype on the node.
* **DeleteProcessedFile** - Listener that deletes a processed node and can be setup to delete associated children.
* **EMLParserListener** - Listener that parses an EML (email) file and adds any attachments to the email as child nodes to the main migration node.
* **HtmlToPdfConverter** - Listener used to convert the content of an HTML file from a given node into a PDF file. This listener will retrieve an HTML file from the node and translate it into its string form, so that we can render the content of the HTML into a PDF readable version of the file. The listener can work on the content of the node, or external content indicated by attribute values on the node.
```
boolean useNodeContentForInput: Injected, OPTIONAL. If turned on, the listener will convert the original HTML found on the node's content. Otherwise, it will evaluate the value of {@link originalHtmlFilePathAttr} to retrieve the content from a file path set on the node.
String inputFilePathAttr: Injected, OPTIONAL. If attribute {@link useNodeContentForInput} is false, this attribute will be used to retrieve the original HTML content. Attribute that holds the ORIGINAL file path to the HTML file.
boolean useNodeContentForOutput: Injected, OPTIONAL. If turned on, the listener will set the converted PDF on the node's content. Otherwise, it will evaluate the value of {@link convertedPdfFilePathAttr} to place the converted file on the specified file path.
String outputFilePathAttr: Injected, OPTIONAL. If attribute {@link useNodeContentForOutput} is false, this attribute will be used to determine the file location in which to place the converted PDF content. Attribute containing a full file path where the CONVERTED PDF file will be placed.
```
* **LoadXMLMetadata** - Source listener which loads metadata from an XML file based on injected XPath values.
* **MSGParserListener** - Listener that parses an MSG (email) file and adds any attachments to the email as child nodes to the main migration node. If attachements are MSG, then it converts them to PDF before adding as a child node.
* **MoveFile** - Listener that moves a node to a new location.
```
MoveFile Injectables
* criteriaAttribute - Optional, Name of attribute to be checked to see if listener should be executed.
* criteriaRegex - Optional, Regular expression which criteriaAttribute value must match in order for listener to be executed. If this is not set, the query will always be executed.
* oldLocationExpression - Optional, String expression used to point to the old location of a file.  Can contain tokens which will be resolved by the listener.
* newLocationExpression - Optional, String expression used to point to the new location of a file.  Can contain tokens which will be resolved by the listener.
* fileSeparator - Optional, String used to separate directories on filesystem. Defaults to File.separator.
* transformerFactory - Optional, Transformer factory to be used when resolving tokens.
* deleteEmptySourceFolder - Optional, If true, when the file is moved, the source folder will be checked to see if it's empty. If so, it will be deleted and recursively check it's parent.
* associationNames - Optional, This list holds association names that denote the association nodes to which MoveFile should apply.
```
* **NodeContentFileReader** - Based on a configured attribute name(s), load content into the given node from a file location specified in the given Node Attribute (default is "om_full_file_path").  Can be used as a post-export listener on the Source side or a pre-import listener on the Target side.
* **NodeContentFileReaderP8** - A source listener that loads content from a P8 content store onto the node.
* **NodeTypeFixer** - Listener that "fixes" datatypes that match various patterns (can be setup to fix associated children as well), if possible.
* **SkipNode** - Listener which skips the node if the criteria is not met.
* **SplitPDFListener** - Listener used to split the PDF content of a node being migrated based on configured attributes and then made to be the node's primary content or be made into a secondary child node.
```
SplitPDFListener Injectables
* criteriaAttribute - Optional, Name of attribute to be checked to see if listener should be executed.
* criteriaRegex - Optional, Regular expression which criteriaAttribute value must match in order for listener to be executed. If this is not set, the query will always be executed.
* String startPageAttribute: Injected, REQUIRED. Name of attribute to be pulled from the node that contains the value that tells the listener the start page to split on.
* String endPageAttribute: Injected, OPTIONAL. Name of attribute to be pulled from the node that contains the value that tells the listener the end page to split on.
* boolean shouldDefaultEndPageIfBlank: Injected, OPTIONAL. Boolean that tells the listener whether or not to default the end of the PDF for the end page if one isn't specified.
* String splitChildType: Injected, OPTIONAL. Specified content type to be set on the newly created split PDF (if creating a child node).
* String splitPdfAssociationName: Injected, OPTIONAL. The name of the association the primary PDF and the child split PDF share (if creating a child node).
```
* **TikaMimeTypeGenerator** - This is a listener that looks at a filepath and figures out the mimetype of the document using Tika. It sets this mimetype on the node.
* **TranslateAttrListener** - This is the rosetta listener you need to configure. This helps you map a particular value to a corresponding value defined in a Rosetta. 
* **UpdateGlobalMigrationStatListener** - Listener that updates any additional global migration statistics stored on the Migration Log - allows you to track running totals across an entire migration.
```
UpdateGlobalMigrationStatListener injectables
* migrationLog: Injected, REQUIRED, a reference to the migration log.
* Map<String, String> nodeAttrsToGlobalProps: Injected, REQUIRED, a map of node attribute names to the name of the global prop they should be added to.
```
* **SuggestRListener** - Adds a document to the SuggestR database, and using the information on the node and its primary content, reaches out to SuggestR to retrieve data from the document. All information received from SuggestR will be bound on the node, using the OC names that were part of the initial SuggestR configuration for the given template. This listener expects a primary key to be configured as an attribute name on the node, as well as the primary content to be a pdf.

# AWS
* **CopyFileS3PipelineListener** - Pipeline listener to copy a file into S3 after the migration has finished. This is useful for copying log files or CSV output.


# Azure
* **ContentFileWriterAzure** - Uploads the node's content to Azure.
* **AzureContentReader** - Reads content from Azure and sets that content on the node.

# AlfrescoCMIS Source
* **AlfrescoAddRenditionListener** - Queries Alfresco with the node's ID to get it's tsg:rendition and adds a new Migration Node for the rendition.

# AlfrescoCMIS Target
* **Audit Creator** - If audit trail exist as an attribute on the node, this adds the audit trail to the target node and migrates it in.`AlfrescoAuditCreator`
* **Redaction Listener** - Listener which utilizes Aspose functionality to redact terms from PDF documents based on the injected lists of terms or document properties. Has a boolean injectable "redactNodeContent" which determines if the redacted document should be saved to the node or to a different url. `RedactionListener`
* **Link Alfresco Node To Parents** - Listener which will link a newly created Alfresco node with other folders in the Alfresco repository, in case that Alfresco node had multiple parents in the source. This listener will create the folders in the target Alfresco if they don't exist. Has a string injectable "folderType" where you can inject the fully qualified name of the folder type desired for created folders. 
* **AlfrescoQuerier** - Executes the configured Alfresco CMIS query. Optionally binds query column results to the node.

# DCTM Source
* **Audit Loader** - If a client wants to preserve the audit trails from Documentum, this adds the audit trail to the node `DctmAuditLoader`

# DCTM Target

# Elasticsearch
* **NodeWriterElasticsearch** - Writers node properties onto Elasticsearch. Primary key is configurable and content can be indexed as well.

# FileNet
* **FileNetDirectContentLoader** - Listener extracts and reads content from a FileNet-based location. It can extract single files from a .dat file, or migrate individual pieces of content. Will also stitch multi-page content together into a PDF if it is configured to do so.

# FileSystem Source

# FileSystem Target

# HBase
* **AddAssociationForDuplicateDocListener** - For HBase delta migrations, this listener is designed to be used in conjunction with the DuplicateNodeFinderSolr (injecting existsInTargetAttrName="om_version_exists_in_target"), and the MigrationTargetHBase with "om_version_exists_in_target" injected into the associationNames list and current_b and latest_b mapped to false in the associationAttrValuesMap. If the version of the ID existing in the target is not equal to the node's (or any association's versions if associationType is injected), then a RESERVED_EXISTS_IN_TARGET association will be created for the document so that the HBase Target has the ability to set this version's current_b and latest_b to false.
* **HBaseDeleteListener** - Deletes objects from HBase using each node's injected idToDeleteAttr.
* **UpdateAuditTrailListener** - Overrides the audit trail for a doc existing in HBase using the specified audit trail properties on the node (and the association nodes, if applicable).
* **UpdateRelationListener** - Updates a relation property (P:rel_hpi_folder_note_ss) for a row in hbase. The updated row represents the parent of the node. The listener gets the existing property and adds the node's objectId to the repeating attribute. If the node has associated nodes the listener also adds the objectId of each associated node to the repeating attribute.

# OpenContent-Rest Target
* **GetAuditEventListener** - Fetches audits from OpenContent for a document using a REST API endpoint.
* **CreateAuditEventListener** - Creates an audit from OpenContent for a document using a REST API endpoint.
* **OCPicklistAttributeMapper** - Allows the user to utilize the OC picklist endpoint to set an attributes value on a migration node

# Solr
* **QueryForAclObjectsUsingSolr** - A pipeline listener that queries Solr to add two extra properties to the pipeline: a map of ACL objects, and a map of security type conditions. This is an optional listener for migrations into the HBase target.
* **DuplicateNodeFinderSolr** - Determines whether or not the given node exists in the target by querying Solr using current_b:true, latest_b:true, and an injected attribute. Populates the injected existsInTargetAttrName (defaults to "om_exists_in_target") with the first ID found in Solr.
* **SolrDeleteListener** - Deletes objects from Solr using each node's injected idToDeleteAttr.
* **TargetSolrListener** - Used to index attributes for each node in Solr. Note that this Listener does not commit to Solr. The pipeline listener `commitToSolr` will perform the commit in batches as the migration runs. Both listeners are necessary in order to see the results of your migration in Solr. 
* **DuplicateNodeFinderSolr** -  Determines whether or not the given node exists in the target by querying Solr using current_b:true, latest_b:true, and an injected attribute.

# Pipeline Listeners
* **CommitToSolr** - Works in conjunction to the `TargetSolrListener`. This listener makes the actual commits to Solr in waves including multiple nodes each time as this is an expensive process to do for each node.