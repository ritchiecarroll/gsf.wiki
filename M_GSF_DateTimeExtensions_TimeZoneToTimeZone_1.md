# DateTimeExtensions.TimeZoneToTimeZone Method (DateTime, TimeZoneInfo, TimeZoneInfo)
 

Converts given timestamp from one time zone to another.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> TimeZoneToTimeZone(
	this <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> timestamp,
	<a href="http://msdn2.microsoft.com/en-us/library/bb396389" target="_blank">TimeZoneInfo</a> sourceTimeZone,
	<a href="http://msdn2.microsoft.com/en-us/library/bb396389" target="_blank">TimeZoneInfo</a> destinationTimeZone
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function TimeZoneToTimeZone ( 
	timestamp As <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>,
	sourceTimeZone As <a href="http://msdn2.microsoft.com/en-us/library/bb396389" target="_blank">TimeZoneInfo</a>,
	destinationTimeZone As <a href="http://msdn2.microsoft.com/en-us/library/bb396389" target="_blank">TimeZoneInfo</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> TimeZoneToTimeZone(
	<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> timestamp, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb396389" target="_blank">TimeZoneInfo</a>^ sourceTimeZone, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb396389" target="_blank">TimeZoneInfo</a>^ destinationTimeZone
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member TimeZoneToTimeZone : 
        timestamp : <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> * 
        sourceTimeZone : <a href="http://msdn2.microsoft.com/en-us/library/bb396389" target="_blank">TimeZoneInfo</a> * 
        destinationTimeZone : <a href="http://msdn2.microsoft.com/en-us/library/bb396389" target="_blank">TimeZoneInfo</a> -> <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.DateTimeExtensions.TimeZoneToTimeZone = function(timestamp, sourceTimeZone, destinationTimeZone);
```


#### Parameters
&nbsp;<dl><dt>timestamp</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">System.DateTime</a><br />Timestamp in source time zone to be converted to time in destination time zone.</dd><dt>sourceTimeZone</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb396389" target="_blank">System.TimeZoneInfo</a><br />Time zone for given source timestamp.</dd><dt>destinationTimeZone</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb396389" target="_blank">System.TimeZoneInfo</a><br />Desired end time zone for given source timestamp.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a><br />
Timestamp in destination time zone.


#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_DateTimeExtensions">DateTimeExtensions Class</a><br /><a href="Overload_GSF_DateTimeExtensions_TimeZoneToTimeZone">TimeZoneToTimeZone Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />