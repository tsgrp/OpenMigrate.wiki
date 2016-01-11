##Transfomer Overview
All transformers are used during the mapping process of a migration. They utilize attributes as parameters, each delimited by a ~. Transformers are written like this: `@{idNameOfTransformer~param1~param2~...}`.

Here's an example of attributes using transformers during the mapping of a migration:
```groovy
...
  #Example of original attribute om_name: PW-HU001_123456.PDF
  <attribute-mapping attr="om_ge_id_temp" type="java.lang.String">
      <value val="@{XSubstringBeforeFirst~om_name~_}" />
  </attribute-mapping>
  <attribute-mapping attr="om_ge_id" type="java.lang.String">
      <value val="@{XSubstringAfterLast~om_ge_id_temp~-}" />
  </attribute-mapping>
  #Resulting value for om_ge_id: HU001_123456
...			

```

####FileNetDateTransformer
* Transformer to convert the given FileNet date value in attribute $1 (number of days since 1/1/1970) to a String date, using the {@link java.text.SimpleDateFormat} $2.

####IfNullTransformer
* Transformer to investigate the value of the Node attribute $1; if missing, null or blank use $2; otherwise the value of node.get($1).

####MatchAndSwitchTransformer

####MultiSourceSwitchTransformer

####QumasNameTransformer

####RemoveTrailingWhitespaceTransformer
* Transformer that removes trailing whitespaces from an attr value.  There is only one argument for this transformer: the attribute to be modified.

####ReplaceTransformer
* Transformer (arguments delimited by "~") to investigate the value of the Node attribute $1; replace all instances of the string specified by $2 with $3, in order (see {@link StringUtils#replace(String, String, String)}).  If node has no such attribute, or its value is null, return "".

####ReplaceCharsTransformer
* Transformer (arguments delimited by "~") to investigate the value of the Node attribute $1; replace all characters specified by $2 with characters specified by $3, in order (see {@link StringUtils#replaceChars(String, String, String)}).  If node has no such attribute, or its value is null, return "".

####ReplaceFirstTransformer
* Transformer (arguments delimited by "~") to investigate the value of the Node attribute $1; replace all strings specified by $2 with string specified by $3, in order (see {@link StringUtils#replaceChars(String, String, String)}).  If node has no such attribute, or its value is null, return "".

####StaticSequenceTransformer
* Transformer replaces its token with a numeric sequence, obtained atomically.

####SwitchTransformer

####SubstringAfterLastTransformer
* Transformer used to to update the value of the Node attribute $1 to be the substring after the last instance of $2 within the value currently stored for attribute $1. If node has no such substring, or its value is null, return "".

####SubstringAfterFirstTransformer
* Transformer used to to update the value of the Node attribute $1 to be the substring after the first instance of $2 within the value currently stored for attribute $1. If node has no such substring, or its value is null, return "".

####SubstringBeforeFirstTransformer
* Transformer used to to update the value of the Node attribute $1 to be the substring before the first instance of $2 within the value currently stored for attribute $1. If node has no such substring, or its value is null, return "".

####SubstringBeforeLastTransformer
* Transformer used to to update the value of the Node attribute $1 to be the substring before the last instance of $2 within the value currently stored for attribute $1. If node has no such substring, or its value is null, return "".

####ToLowercaseTransformer
* Transformer (arguments delimited by "~") allows values to be converted to lowercase values.

####ToUppercaseTransformer
* Transformer (arguments delimited by "~") allows values to be converted to UPPERCASE values.
