# StringExtensions Class
 

Defines extension functions related to string manipulation.

Defines extension functions related to string manipulation.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.StringExtensions<br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class StringExtensions
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public NotInheritable Class StringExtensions
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
public ref class StringExtensions abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
type StringExtensions =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.StringExtensions = function();

Type.createClass(
	'GSF.StringExtensions');
```

The StringExtensions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_Base64Decode">Base64Decode</a></td><td>
Decodes a given base-64 encoded string encoded with <a href="M_GSF_StringExtensions_Base64Encode">Base64Encode(String)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_Base64Encode">Base64Encode</a></td><td>
Encodes a string into a base-64 string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_CenterText">CenterText(String, Int32)</a></td><td>
Centers text within the specified maximum length, biased to the left. Text will be padded to the left and right with spaces. If value is greater than specified maximum length, value returned will be truncated from the right.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_CenterText_1">CenterText(String, Int32, Char)</a></td><td>
Centers text within the specified maximum length, biased to the left. Text will be padded to the left and right with specified padding character. If value is greater than specified maximum length, value returned will be truncated from the right.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_CharCount">CharCount</a></td><td>
Counts the total number of the occurrences of a character in the given string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_ConvertToType">ConvertToType(String, Type)</a></td><td>
Converts this string into the specified type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_ConvertToType_1">ConvertToType(String, Type, CultureInfo)</a></td><td>
Converts this string into the specified type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_ConvertToType__1">ConvertToType(T)(String)</a></td><td>
Converts this string into the specified type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_ConvertToType__1_1">ConvertToType(T)(String, CultureInfo)</a></td><td>
Converts this string into the specified type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_EnsureEnd">EnsureEnd(String, Char)</a></td><td>
Ensures a string ends with a specific character.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_EnsureEnd_2">EnsureEnd(String, String)</a></td><td>
Ensures a string ends with a specific string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_EnsureEnd_1">EnsureEnd(String, Char, Boolean)</a></td><td>
Ensures a string ends with a specific character.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_EnsureStart">EnsureStart(String, Char)</a></td><td>
Ensures a string starts with a specific character.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_EnsureStart_2">EnsureStart(String, String)</a></td><td>
Ensures a string starts with a specific string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_EnsureStart_1">EnsureStart(String, Char, Boolean)</a></td><td>
Ensures a string starts with a specific character.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_GetSegments">GetSegments</a></td><td>
Turns source string into an array of string segments - each with a set maximum width - for parsing or displaying.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_IndexOfRepeatedChar">IndexOfRepeatedChar(String)</a></td><td>
Searches a string for an instance of a repeated character.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_IndexOfRepeatedChar_1">IndexOfRepeatedChar(String, Char)</a></td><td>
Searches a string for a repeated instance of the specified *characterToFind*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_IndexOfRepeatedChar_3">IndexOfRepeatedChar(String, Int32)</a></td><td>
Searches a string for an instance of a repeated character from specified *startIndex*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_IndexOfRepeatedChar_2">IndexOfRepeatedChar(String, Char, Int32)</a></td><td>
Searches a string for a repeated instance of the specified *characterToFind* from specified *startIndex*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_IsAllDigits">IsAllDigits</a></td><td>
Tests to see if a string is contains only digits based on Char.IsDigit function.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_IsAllLetters">IsAllLetters(String)</a></td><td>
Tests to see if a string contains only letters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_IsAllLetters_1">IsAllLetters(String, Boolean)</a></td><td>
Tests to see if a string contains only letters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_IsAllLettersOrDigits">IsAllLettersOrDigits(String)</a></td><td>
Tests to see if a string contains only letters or digits.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_IsAllLettersOrDigits_1">IsAllLettersOrDigits(String, Boolean)</a></td><td>
Tests to see if a string contains only letters or digits.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_IsAllLower">IsAllLower</a></td><td>
Tests to see if a string's letters are all lower case.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_IsAllNumbers">IsAllNumbers</a></td><td>
Tests to see if a string contains only numbers based on Char.IsNumber function.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_IsAllUpper">IsAllUpper</a></td><td>
Tests to see if a string's letters are all upper case.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_IsNullOrWhiteSpace">IsNullOrWhiteSpace</a></td><td>
Test to see if the provided string is null or contains only whitespace characters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_IsPlural">IsPlural</a></td><td>
Determines whether the specified word is plural.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_IsSingular">IsSingular</a></td><td>
Determines whether the specified word is singular.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_JoinKeyValuePairs">JoinKeyValuePairs</a></td><td>
Combines a dictionary of key-value pairs in to a string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_NotEmpty">NotEmpty(String)</a></td><td>
Ensures parameter is not an empty or null string. Returns a single space if test value is empty.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_NotEmpty_1">NotEmpty(String, String)</a></td><td>
Ensures parameter is not an empty or null string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_ParseBoolean">ParseBoolean</a></td><td>
Parses a string intended to represent a boolean value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_ParseKeyValuePairs">ParseKeyValuePairs</a></td><td>
Parses key/value pair expressions from a string. Parameter pairs are delimited by *keyValueDelimiter* and multiple pairs separated by *parameterDelimiter*. Supports encapsulated nested expressions.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_QuoteWrap">QuoteWrap</a></td><td>
Wraps *value* in the *quoteChar*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_RegexDecode">RegexDecode</a></td><td>
Decodes the specified Regular Expression character back into a standard Unicode character.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_RemoveCharacters">RemoveCharacters</a></td><td>
Removes all characters passing delegate test from a string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_RemoveControlCharacters">RemoveControlCharacters</a></td><td>
Removes all control characters from a string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_RemoveCrLfs">RemoveCrLfs</a></td><td>
Removes all carriage returns and line feeds from a string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_RemoveDuplicates">RemoveDuplicates</a></td><td>
Removes duplicate character strings (adjoining replication) in a string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_RemoveDuplicateWhiteSpace">RemoveDuplicateWhiteSpace(String)</a></td><td>
Replaces all repeating white space with a single space.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_RemoveDuplicateWhiteSpace_1">RemoveDuplicateWhiteSpace(String, Char)</a></td><td>
Replaces all repeating white space with specified spacing character.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_RemoveInvalidFileNameCharacters">RemoveInvalidFileNameCharacters</a></td><td>
Removes all invalid file name characters (\ / : * ? " < > |) from a string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_RemoveNull">RemoveNull</a></td><td>
Removes the terminator ('\0') from a null terminated string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_RemoveWhiteSpace">RemoveWhiteSpace</a></td><td>
Removes all white space (as defined by IsWhiteSpace) from a string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_ReplaceCaseInsensitive">ReplaceCaseInsensitive</a></td><td>
Performs a case insensitive string replacement.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_ReplaceCharacters">ReplaceCharacters</a></td><td>
Replaces all characters passing delegate test with specified replacement character.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_ReplaceControlCharacters">ReplaceControlCharacters(String)</a></td><td>
Replaces all control characters in a string with a single space.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_ReplaceControlCharacters_1">ReplaceControlCharacters(String, Char)</a></td><td>
Replaces all control characters in a string with specified replacement character.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_ReplaceCrLfs">ReplaceCrLfs</a></td><td>
Replaces all carriage return and line feed characters (as well as CR/LF sequences) in a string with specified replacement character.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_ReplaceInvalidFileNameCharacters">ReplaceInvalidFileNameCharacters</a></td><td>
Replaces all invalid file name characters (\ / : * ? " < > |) in a string with the specified *replacementCharacter*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_ReplaceWhiteSpace">ReplaceWhiteSpace</a></td><td>
Replaces all white space characters (as defined by IsWhiteSpace) with specified replacement character.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_Reverse">Reverse</a></td><td>
Reverses the order of the characters in a string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_ToCamelCase">ToCamelCase</a></td><td>
Converts first letter of string to lower-case.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_ToPascalCase">ToPascalCase</a></td><td>
Converts first letter of string to upper-case.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_ToPlural">ToPlural</a></td><td>
Returns the plural form of the specified word.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_ToSecureString">ToSecureString</a></td><td>
Converts the given string into a <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_ToSingular">ToSingular</a></td><td>
Returns the singular form of the specified word.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_ToStream">ToStream</a></td><td>
Converts string into a stream using the specified *encoding*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_ToStreamAsync">ToStreamAsync</a></td><td>
Asynchronously converts string into a stream using the specified *encoding*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_ToTitleCase">ToTitleCase</a></td><td>
Converts the provided string into title case (upper case first letter of each word).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_ToUnsecureString">ToUnsecureString</a></td><td>
Converts the given <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a> into a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_TrimWithEllipsisEnd">TrimWithEllipsisEnd</a></td><td>
Places an ellipsis at the end of a string as it is trimmed to length specified.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_TrimWithEllipsisMiddle">TrimWithEllipsisMiddle</a></td><td>
Places an ellipsis in the middle of a string as it is trimmed to length specified.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_TruncateLeft">TruncateLeft</a></td><td>
Truncates the provided string from the left if it is longer that specified length.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_TruncateRight">TruncateRight</a></td><td>
Truncates the provided string from the right if it is longer that specified length.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_StringExtensions_UriEncode">UriEncode</a></td><td>
Escapes string using URL encoding.</td></tr></table>&nbsp;
<a href="#stringextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />