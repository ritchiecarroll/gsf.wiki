# Common Class
 

Defines common global functions.

Defines common global functions.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Common<br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class Common
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public NotInheritable Class Common
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
public ref class Common abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
type Common =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Common = function();

Type.createClass(
	'GSF.Common');
```

The Common type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Common_SystemTimer">SystemTimer</a></td><td>
Gets a high-resolution number of seconds, including fractional seconds, that have elapsed since 12:00:00 midnight, January 1, 0001.</td></tr></table>&nbsp;
<a href="#common-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_GSF_Common_CreateArray__1">CreateArray(T)(Int32)</a></td><td>
Creates a strongly-typed Array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_GSF_Common_CreateArray__1_1">CreateArray(T)(Int32, T)</a></td><td>
Creates a strongly-typed Array with an initial value parameter.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Common_GetApplicationType">GetApplicationType</a></td><td>
Gets the type of the currently executing application.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Common_GetAvailablePhysicalMemory">GetAvailablePhysicalMemory</a></td><td>
Gets the available physical system memory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Common_GetOSPlatformID">GetOSPlatformID</a></td><td>
Gets the operating system <a href="http://msdn2.microsoft.com/en-us/library/3a8hyw88" target="_blank">PlatformID</a></td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Common_GetOSProductName">GetOSProductName</a></td><td>
Gets the operating system product name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Common_GetProcessMemory">GetProcessMemory</a></td><td>
Gets the memory usage by the current process.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Common_GetTotalPhysicalMemory">GetTotalPhysicalMemory</a></td><td>
Gets the total physical system memory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Common_IIf__1">IIf(T)</a></td><td>
Returns one of two strongly-typed objects.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Common_IsDefaultValue">IsDefaultValue</a></td><td>
Determines if given item is equal to its default value (e.g., null or 0.0).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Common_IsNonStringReference">IsNonStringReference</a></td><td>
Determines if given item is a reference type but not a string.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Common_IsNumeric">IsNumeric</a></td><td>
Determines if given *item* is, or can be interpreted to be, a numeric type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Common_IsNumericType">IsNumericType</a></td><td>
Determines if given *item* is a numeric type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Common_IsReference">IsReference</a></td><td>
Determines if given item is a reference type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Common_Max__1">Max(T)</a></td><td>
Returns the largest item from a list of parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Common_Mid__1">Mid(T)</a></td><td>
Returns the value that is neither the largest nor the smallest.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Common_Min__1">Min(T)</a></td><td>
Returns the smallest item from a list of parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Common_NotNull">NotNull</a></td><td>
Returns *value* if not `null`; otherwise *nonNullValue*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Common_ToNonNullNorEmptyString__1">ToNonNullNorEmptyString(T)</a></td><td>
Converts value to string; null objects, DBNull objects or empty strings will return specified *nonNullNorEmptyValue*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Common_ToNonNullNorWhiteSpace__1">ToNonNullNorWhiteSpace(T)</a></td><td>
Converts value to string; null objects, DBNull objects, empty strings or all white space strings will return specified *nonNullNorWhiteSpaceValue*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Common_ToNonNullString">ToNonNullString(String)</a></td><td>
Makes sure returned string value is not null; if this string is null, empty string ("") will be returned.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Common_ToNonNullString__1">ToNonNullString(T)(T)</a></td><td>
Converts value to string; null objects (or DBNull objects) will return an empty string ("").</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Common_ToNonNullString__1_1">ToNonNullString(T)(T, String)</a></td><td>
Converts value to string; null objects (or DBNull objects) will return specified *nonNullValue*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Common_TypeConvertFromString">TypeConvertFromString(String, Type)</a></td><td>
Converts this string into the specified type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Common_TypeConvertFromString_1">TypeConvertFromString(String, Type, CultureInfo)</a></td><td>
Converts this string into the specified type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Common_TypeConvertToString">TypeConvertToString(Object)</a></td><td>
Converts *value* to a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> using an appropriate <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Common_TypeConvertToString_1">TypeConvertToString(Object, CultureInfo)</a></td><td>
Converts *value* to a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> using an appropriate <a href="http://msdn2.microsoft.com/en-us/library/x1z9x06x" target="_blank">TypeConverter</a>.</td></tr></table>&nbsp;
<a href="#common-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Common_IsMono">IsMono</a></td><td>
Determines if the code base is currently running under Mono.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Common_IsPosixEnvironment">IsPosixEnvironment</a></td><td>
Determines if the current system is a POSIX style environment.</td></tr></table>&nbsp;
<a href="#common-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />