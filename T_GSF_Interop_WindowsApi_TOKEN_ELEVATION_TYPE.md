# WindowsApi.TOKEN_ELEVATION_TYPE Enumeration
 

Win32 TOKEN_ELEVATION_TYPE enumeration.

**Namespace:**&nbsp;<a href="N_GSF_Interop">GSF.Interop</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum TOKEN_ELEVATION_TYPE
```

**VB**<br />
``` VB
Public Enumeration TOKEN_ELEVATION_TYPE
```

**C++**<br />
``` C++
public enum class TOKEN_ELEVATION_TYPE
```

**F#**<br />
``` F#
type TOKEN_ELEVATION_TYPE
```

**JavaScript**<br />
``` JavaScript
GSF.Interop.TOKEN_ELEVATION_TYPE = function();
GSF.Interop.TOKEN_ELEVATION_TYPE.createEnum('GSF.Interop.TOKEN_ELEVATION_TYPE', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_ELEVATION_TYPE.TokenElevationTypeDefault">**TokenElevationTypeDefault**</td><td>1</td><td>The token does not have a linked token.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_ELEVATION_TYPE.TokenElevationTypeFull">**TokenElevationTypeFull**</td><td>2</td><td>The token is an elevated token.</td></tr><tr><td /><td target="F:GSF.Interop.WindowsApi.TOKEN_ELEVATION_TYPE.TokenElevationTypeLimited">**TokenElevationTypeLimited**</td><td>3</td><td>The token is a limited token.</td></tr></table>

## Remarks
Enumeration indicates the elevation type of token being queried by the GetTokenInformation function or set by the SetTokenInformation function.

## See Also


#### Reference
<a href="N_GSF_Interop">GSF.Interop Namespace</a><br />