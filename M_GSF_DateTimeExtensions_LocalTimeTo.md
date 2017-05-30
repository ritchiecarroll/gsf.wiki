# DateTimeExtensions.LocalTimeTo Method (DateTime, String)
 

Converts given local time to time in specified time zone.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> LocalTimeTo(
	this <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> timestamp,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> destinationTimeZoneStandardName
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function LocalTimeTo ( 
	timestamp As <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>,
	destinationTimeZoneStandardName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> LocalTimeTo(
	<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> timestamp, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ destinationTimeZoneStandardName
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member LocalTimeTo : 
        timestamp : <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> * 
        destinationTimeZoneStandardName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.DateTimeExtensions.LocalTimeTo = function(timestamp, destinationTimeZoneStandardName);
```


#### Parameters
&nbsp;<dl><dt>timestamp</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">System.DateTime</a><br />Timestamp in local time to be converted to time in specified time zone.</dd><dt>destinationTimeZoneStandardName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Standard name of desired end time zone for given timestamp.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a><br />
Timestamp in specified time zone.


#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_DateTimeExtensions">DateTimeExtensions Class</a><br /><a href="Overload_GSF_DateTimeExtensions_LocalTimeTo">LocalTimeTo Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />