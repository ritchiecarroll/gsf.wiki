# ZeroMQServer.EndpointFormatRegex Field
 

Regular expression used to validate the format for a ZeroMQ endpoint.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public const <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> EndpointFormatRegex = "(?<protocol>.+)\://(?<host>(\[.+\]|[^\:])+)(\:(?<port>\d+$))?"
```

**VB**<br />
``` VB
Public Const EndpointFormatRegex As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = "(?<protocol>.+)\://(?<host>(\[.+\]|[^\:])+)(\:(?<port>\d+$))?"
```

**C++**<br />
``` C++
public:
literal <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ EndpointFormatRegex = "(?<protocol>.+)\://(?<host>(\[.+\]|[^\:])+)(\:(?<port>\d+$))?"
```

**F#**<br />
``` F#
static val mutable EndpointFormatRegex: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>
```

**JavaScript**<br />
``` JavaScript
var GSF.Communication.ZeroMQServer.EndpointFormatRegex
```


#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## Remarks

Matches the following valid example input:<br /> - tcp://127.0.0.1:5959<br /> - tcp://[::1]:5959<br /> - tcp://dnsname.org:8186<br /> - pgm://[FF01:0:0:0:0:0:0:1]:6565<br /> - pgm://224.0.0.1:6565<br /> - inproc://pipe-name<br />


## See Also


#### Reference
<a href="T_GSF_Communication_ZeroMQServer">ZeroMQServer Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />