# DateTimeExtensions.BaselinedTimestamp Method 
 

Creates a baselined timestamp which begins at the specified time interval.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> BaselinedTimestamp(
	this <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> timestamp,
	<a href="T_GSF_BaselineTimeInterval">BaselineTimeInterval</a> interval
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function BaselinedTimestamp ( 
	timestamp As <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>,
	interval As <a href="T_GSF_BaselineTimeInterval">BaselineTimeInterval</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> BaselinedTimestamp(
	<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> timestamp, 
	<a href="T_GSF_BaselineTimeInterval">BaselineTimeInterval</a> interval
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member BaselinedTimestamp : 
        timestamp : <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> * 
        interval : <a href="T_GSF_BaselineTimeInterval">BaselineTimeInterval</a> -> <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.DateTimeExtensions.BaselinedTimestamp = function(timestamp, interval);
```


#### Parameters
&nbsp;<dl><dt>timestamp</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">System.DateTime</a><br />Timestamp to baseline.</dd><dt>interval</dt><dd>Type: <a href="T_GSF_BaselineTimeInterval">GSF.BaselineTimeInterval</a><br /><a href="T_GSF_BaselineTimeInterval">BaselineTimeInterval</a> to which *timestamp* should be baselined.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a><br />A new <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> value that represents a baselined timestamp that begins at the specified <a href="T_GSF_BaselineTimeInterval">BaselineTimeInterval</a>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
Baselining to the <a href="T_GSF_BaselineTimeInterval">Second</a> would return the <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> value starting at zero milliseconds.<br /> Baselining to the <a href="T_GSF_BaselineTimeInterval">Minute</a> would return the <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> value starting at zero seconds and milliseconds.<br /> Baselining to the <a href="T_GSF_BaselineTimeInterval">Hour</a> would return the <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> value starting at zero minutes, seconds and milliseconds.<br /> Baselining to the <a href="T_GSF_BaselineTimeInterval">Day</a> would return the <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> value starting at zero hours, minutes, seconds and milliseconds.<br /> Baselining to the <a href="T_GSF_BaselineTimeInterval">Month</a> would return the <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> value starting at day one, zero hours, minutes, seconds and milliseconds.<br /> Baselining to the <a href="T_GSF_BaselineTimeInterval">Year</a> would return the <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> value starting at month one, day one, zero hours, minutes, seconds and milliseconds.

## See Also


#### Reference
<a href="T_GSF_DateTimeExtensions">DateTimeExtensions Class</a><br /><a href="N_GSF">GSF Namespace</a><br />