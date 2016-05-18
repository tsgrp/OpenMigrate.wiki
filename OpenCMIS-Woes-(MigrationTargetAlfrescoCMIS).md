# Create Version Issues
```
    Error creating version 0900000e80001217 on document workspace://SpacesStore/b0e6b0d3-41fd-4f61-8f88-4e222fa69234;1.1: Object not found: workspace://SpacesStore/b0e6b0d3-41fd-4f61-8f88-4e222fa69234;1.2
```

0. that object not found basically just means that SOME error happened on the alfresco side- not necessarly that the object wasnt found
1. check alfresco logs see if there’s anything useful
2. what version of cmis are you using? turns out we should always be using 1.0 but make sure you’re using the right alfresco object factory
3. worst case you can debug within alfresco and see if any properties you need are missing

Try:
```
    ObjectId vId = version.checkIn(createMajorVersion, versionProperties, null, "");
    AlfrescoDocument versionedDocument = (AlfrescoDocument) session.getObject(vId);
    versionedDocument.setContentStream(versionContent, true);
    node.setTargetId(vId.getId());
```

Or...
If you're using later versions of Alfresco, try disabling the thumbnail server. The thumbnail service tries to asynchronously create a thumbnail and then add it to the document, which can collide with other checkout/checkins that are happening.
```
system.thumbnail.generate=false
```