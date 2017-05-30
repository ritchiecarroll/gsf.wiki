# DateTimeExtensions.UniversalTimeTo Method (DateTime, String)
 

Converts the specified Universally Coordinated Time timestamp to timestamp in specified time zone.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> UniversalTimeTo(
	this <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> universalTimestamp,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> destinationTimeZoneStandardName
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function UniversalTimeTo ( 
	universalTimestamp As <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>,
	destinationTimeZoneStandardName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> UniversalTimeTo(
	<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> universalTimestamp, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ destinationTimeZoneStandardName
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member UniversalTimeTo : 
        universalTimestamp : <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> * 
        destinationTimeZoneStandardName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.DateTimeExtensions.UniversalTimeTo = function(universalTimestamp, destinationTimeZoneStandardName);
```


#### Parameters
&nbsp;<dl><dt>universalTimestamp</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">System.DateTime</a><br />The Universally Coordinated Time timestamp that is to be converted.</dd><dt>destinationTimeZoneStandardName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The time zone standard name to which the Universally Coordinated Time timestamp is to be converted to.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a><br />The timestamp in the specified time zone.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_DateTimeExtensions">DateTimeExtensions Class</a><br /><a href="Overload_GSF_DateTimeExtensions_UniversalTimeTo">UniversalTimeTo Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />