# DateTimeExtensions.DistanceBeyondSecond Method 
 

Gets the distance, in <a href="T_GSF_Ticks">Ticks</a>, beyond the top of the *timestamp* second.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Ticks">Ticks</a> DistanceBeyondSecond(
	this <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> timestamp
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function DistanceBeyondSecond ( 
	timestamp As <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>
) As <a href="T_GSF_Ticks">Ticks</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="T_GSF_Ticks">Ticks</a> DistanceBeyondSecond(
	<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> timestamp
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member DistanceBeyondSecond : 
        timestamp : <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> -> <a href="T_GSF_Ticks">Ticks</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.DateTimeExtensions.DistanceBeyondSecond = function(timestamp);
```


#### Parameters
&nbsp;<dl><dt>timestamp</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">System.DateTime</a><br />Timestamp to evaluate.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Ticks">Ticks</a><br />Timestamp's tick distance from the top of the second.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_DateTimeExtensions">DateTimeExtensions Class</a><br /><a href="N_GSF">GSF Namespace</a><br />