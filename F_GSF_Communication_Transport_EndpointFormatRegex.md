# Transport.EndpointFormatRegex Field
 

Regular expression used to validate the format for an endpoint.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public const <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> EndpointFormatRegex = "(?<host>.+)\:(?<port>\d+$)"
```

**VB**<br />
``` VB
Public Const EndpointFormatRegex As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = "(?<host>.+)\:(?<port>\d+$)"
```

**C++**<br />
``` C++
public:
literal <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ EndpointFormatRegex = "(?<host>.+)\:(?<port>\d+$)"
```

**F#**<br />
``` F#
static val mutable EndpointFormatRegex: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>
```

**JavaScript**<br />
``` JavaScript
var GSF.Communication.Transport.EndpointFormatRegex
```


#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## Remarks

Matches the following valid input:<br /> - localhost:80<br /> - 127.0.0.1:80<br /> - [::1]:80<br /> - [FEDC:BA98:7654:3210:FEDC:BA98:7654:3210]:80


## See Also


#### Reference
<a href="T_GSF_Communication_Transport">Transport Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />