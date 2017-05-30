# UserInfo.GetBuiltInLocalGroups Method 
 

Returns a sorted list of the common built-in local groups. On Windows these groups have a domain name of BUILTIN.

**Namespace:**&nbsp;<a href="N_GSF_Identity">GSF.Identity</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] GetBuiltInLocalGroups()
```

**VB**<br />
``` VB
Public Shared Function GetBuiltInLocalGroups As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>()
```

**C++**<br />
``` C++
public:
static array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ GetBuiltInLocalGroups()
```

**F#**<br />
``` F#
static member GetBuiltInLocalGroups : unit -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] 

```

**JavaScript**<br />
``` JavaScript
GSF.Identity.UserInfo.GetBuiltInLocalGroups = function();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>[]<br />Sorted list of the common built-in local groups.

## Remarks
Names in this list will not have a "BUILTIN\" prefix.

## See Also


#### Reference
<a href="T_GSF_Identity_UserInfo">UserInfo Class</a><br /><a href="N_GSF_Identity">GSF.Identity Namespace</a><br />