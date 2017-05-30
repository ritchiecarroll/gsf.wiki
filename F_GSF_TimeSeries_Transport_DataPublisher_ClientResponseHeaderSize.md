# DataPublisher.ClientResponseHeaderSize Field
 

Size of client response header in bytes.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public const <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> ClientResponseHeaderSize = 6
```

**VB**<br />
``` VB
Public Const ClientResponseHeaderSize As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = 6
```

**C++**<br />
``` C++
public:
literal <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> ClientResponseHeaderSize = 6
```

**F#**<br />
``` F#
static val mutable ClientResponseHeaderSize: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>
```

**JavaScript**<br />
``` JavaScript
var GSF.TimeSeries.Transport.DataPublisher.ClientResponseHeaderSize
```


#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Remarks
Header consists of response byte, in-response-to server command byte, 4-byte int representing payload length.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />