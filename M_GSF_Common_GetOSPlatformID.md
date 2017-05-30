# Common.GetOSPlatformID Method 
 

Gets the operating system <a href="http://msdn2.microsoft.com/en-us/library/3a8hyw88" target="_blank">PlatformID</a>

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/3a8hyw88" target="_blank">PlatformID</a> GetOSPlatformID()
```

**VB**<br />
``` VB
Public Shared Function GetOSPlatformID As <a href="http://msdn2.microsoft.com/en-us/library/3a8hyw88" target="_blank">PlatformID</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/3a8hyw88" target="_blank">PlatformID</a> GetOSPlatformID()
```

**F#**<br />
``` F#
static member GetOSPlatformID : unit -> <a href="http://msdn2.microsoft.com/en-us/library/3a8hyw88" target="_blank">PlatformID</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Common.GetOSPlatformID = function();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/3a8hyw88" target="_blank">PlatformID</a><br />The operating system <a href="http://msdn2.microsoft.com/en-us/library/3a8hyw88" target="_blank">PlatformID</a>.

## Remarks
This function will properly detect the platform ID, even if running on Mac.

## See Also


#### Reference
<a href="T_GSF_Common">Common Class</a><br /><a href="N_GSF">GSF Namespace</a><br />