# DateTimeExtensions.UniversalTimeToMountainTime Method 
 

Converts the specified Universally Coordinated Time timestamp to Mountain time timestamp.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> UniversalTimeToMountainTime(
	this <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> universalTimestamp
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function UniversalTimeToMountainTime ( 
	universalTimestamp As <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> UniversalTimeToMountainTime(
	<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> universalTimestamp
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member UniversalTimeToMountainTime : 
        universalTimestamp : <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> -> <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.DateTimeExtensions.UniversalTimeToMountainTime = function(universalTimestamp);
```


#### Parameters
&nbsp;<dl><dt>universalTimestamp</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">System.DateTime</a><br />The Universally Coordinated Time timestamp that is to be converted.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a><br />The timestamp in Mountain time.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_DateTimeExtensions">DateTimeExtensions Class</a><br /><a href="N_GSF">GSF Namespace</a><br />