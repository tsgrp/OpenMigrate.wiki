All transformers are used during the mapping process of a migration. They utilize attributes as parameters, each delimited by a `~`. Transformers are formatted like this: `@{idNameOfTransformer~param1~param2~...}`.


Here's an example of attributes using transformers during the mapping of a migration:
```groovy
...
  <!-- Example of original attribute om_name: PW-HU001_123456.PDF -->
  <attribute-mapping attr="om_ge_id_temp" type="java.lang.String">
      <value val="@{XSubstringBeforeFirst~om_name~_}" />
  </attribute-mapping>
  <attribute-mapping attr="om_ge_id" type="java.lang.String">
      <value val="@{XSubstringAfterLast~om_ge_id_temp~-}" />
  </attribute-mapping>
  <!-- Resulting value for om_ge_id: HU001_123456 -->
...			

```

Below is a list of all transformers, including an explanation of the transformation, a list of parameters and the expected output.


* **AppendTransformer** - appends values from multiple node attributes
* **CharsFromBeginning** - returns a substring of given characters from the beginning of a string to the number specified. If the attribute contains a list of string values, it will replace each item with the substring produced.
* **CharsFromEnd** - returns a substring of characters from the right end of a string to the number specified, by default. Else if "left" is passed in as an additional argument, that substring is trimmed from the end of the attribute value and what's returned is the remaining left portion of the string. If the attribute contains a list of string values, it will replace each item with the substring produced.
* **DateFormatTransformer** - stringifies a date attribute using a specific date format
* **FolderPathParserTransfomer** - parses the folder path contained in a node attribute and extracts the folder name at a specific level
* **IfNullTransformer** - investigates the value of a node attribute. If the attribute is null, blank, or missing, use a specified static value instead - otherwise use the value of the node attribute.

`<value val="@{XIfNullTransformer~attributeName~valueAssignedToAttributeIfNull}" />`
* **IfWithEval** - investigates the value of a node attribute $1 and compares it to another supplied value (an attribute or a hard-coded value) $2. if the evaluation is true, the value of $3 is used, otherwise, the value of $4 is used.

`<value val="@{XIfEvalWith~!om_source_id~01234567890abc~TRUTH~FALLACY}" />`

`<value val="@{XIfEvalWith~!title;.doc~!om_name~!om_name;.;!om_extension~DoesNotMatch}" />` -- (DocTitle.doc evaluated against om_name attr value, if true use om_extension attr value otherwise, use "DoesNotMatch")
* **IncrementTransformer** - increments the value in a node attribute - assumes that the node attribute value can be parsed as an integer
* **LeftTransfomer** - returns x characters from the left of a node attribute
* **MatchAndSwitchTransformer** - checks the value of a node attribute based on a series of regular expressions - when a match is found, the value assigned to the matching regex is returned
* **NormalizeFileNameTransformer** - investigates the value of a node attribute and replaces all invalid filename characters with a specific character. Invalid filename characters are: /\:*?\"<>|
* **RemoveRepeatingValuesTransformer** - removes values matching a regular expression from a node attribute
* **RemoveTrailingWhitespaceTransformer** - removes whitespace from the end of a node attribute value

`<value val="@{XRemoveRepeatingValuesTransfomer~attributeName}" />`
* **ReplaceCharsTransformer** - investigates the value of a node attribute and replaces occurrences of one character with another character (see StringUtils.replaceChars(...))

`<value val="@{XReplaceCharsTransformer~attributeName~charToReplace~newCharValue}" />`
* **ReplaceTransformer** - investigates a node attribute and replaces all occurrences of a string with a different string

`<value val="@{XReplaceTransformer~attributeName~stringToReplace~newStringValue}" />`
* **StaticSequenceTransformer** - returns an incremental numeric value represented as a string
* **SubstringAfterFirstTransformer** - investigates a node attribute and returns a substring after the first occurrence of a particular string 

`<value val="@{XSubstringAfterFirstTransformer~attributeName~stringToSplitBy}" />`
* **SubstringAfterLastTransformer** - investigates a node attribute and returns a substring after the last occurrence of a particular string

`<value val="@{XSubstringAfterLastTransformer~attributeName~stringToSplitBy}" />`
* **SubstringBeforeFirstTransformer** - investigates a node attribute and returns a substring before the first occurrence of a particular string

`<value val="@{XSubstringBeforeFirstTransformer~attributeName~stringToSplitBy}" />`
* **SubstringBeforeLasttTransformer** - investigates a node attribute and returns a substring before the last occurrence of a particular string

`<value val="@{XSubstringAfterLastTransformer~attributeName~stringToSplitBy}" />`

* **SubstringStartEndTransformer** - returns a substring between two integers passed in
* **SwitchTransformer** - checks the value of a node attribute based on a series of strings (not regex) - when a match is found, the value assigned to the matching string is returned
* **ToLowercaseTransformer** - converts a node attribute value to lowercase
* **ToUppercaseTransformer** - converts a node attribute value to uppercase
* **TrimTransformer** - trims leading and trailing whitespace from a node attribute value
* **VersionNumberTransformer** - converts the Documentum repeating version label field to a non-repeating field that contains only the numeric version.
* **ZeroPadTrasnformer** - Ensures that an attribute is of a certain length by either trimming or padding with zeros. 

`<value val="@{XZeroPadTransformed~attributeName~lengthRequired}" />`
* **IfWithEvalRepeating** - Performs a similar function as IfWithEval. The only difference is that the attributes are repeating attributes therefore contain more than one value. $1 will be a node attribute which has repeating values which will be compared to $2 which can be an attribute or a hard coded value. If any of the values in the repeating attribute matches $2, then the value of $3 is used. Otherwise, the value of $4 is used.   

`<value val="@{XIfWithEvalRepeating~!documentCategory~Restricted~R~G}"/>`

* **ReplaceFirstTransformer** - This transformer will take in a list of replacement arguments, which define an attribute to look at, a string to search, and a replacement (string or attr). The transformer will replace the first occurrence of the specified string with a replacement string or value of an attribute, for each of the replacement arguments. The transformer takes in an infinite (theoretically) number of arguments, each following this structure: $1.a will be a node attribute with the value we want to evaluate; $1.b the string we are looking to replace; and $1.c the string or attribute we would like to use as a replacemnt. Here are some example configurations: 

`<value val="@{ReplaceFirstTransformer~om_name;tif;tiff}"/>` (Replace "tif" with "tiff")

`<value val="@{ReplaceFirstTransformer~om_name;tmp;@[om_extension]}"/>` (Replace "tmp" with value of attribute "om_extension")

`<value val="@{ReplaceFirstTransformer~a_status;WITHDRAWN;@[_FAIL_NODE_]}"/>` (Fail nodes with status "WITHDRAWN". See code for details)

`<value val="@{ReplaceFirstTransformer~previous_doc_num;oldClientName;newClientName~previous_doc_num;12345;@[batch_id]}"/>` (Replace instances of old client name with new client name, as well as old batch identifier with new batch identifier.)