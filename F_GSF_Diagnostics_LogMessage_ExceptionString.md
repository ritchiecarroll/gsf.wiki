# LogMessage.ExceptionString Field
 

A string representation of the exception. Can be String.Empty. If loaded from the disk, since exception objects cannot be serialized, the <a href="F_GSF_Diagnostics_LogMessage_Exception">Exception</a> will be null and this field will have the string representation of <a href="F_GSF_Diagnostics_LogMessage_Exception">Exception</a>

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public readonly <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ExceptionString
```

**VB**<br />
``` VB
Public ReadOnly ExceptionString As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
initonly <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ExceptionString
```

**F#**<br />
``` F#
val ExceptionString: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>
```

**JavaScript**<br />
``` JavaScript
var ExceptionString
```


#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## See Also


#### Reference
<a href="T_GSF_Diagnostics_LogMessage">LogMessage Class</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />