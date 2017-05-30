# SecurityMode Enumeration
 

Security modes used by the <a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher</a> to secure data sent over the command channel.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum SecurityMode
```

**VB**<br />
``` VB
Public Enumeration SecurityMode
```

**C++**<br />
``` C++
public enum class SecurityMode
```

**F#**<br />
``` F#
type SecurityMode
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Transport.SecurityMode = function();
GSF.TimeSeries.Transport.SecurityMode.createEnum('GSF.TimeSeries.Transport.SecurityMode', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.SecurityMode.None">**None**</td><td>0</td><td>No security.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.SecurityMode.TLS">**TLS**</td><td>1</td><td>Transport Layer Security.</td></tr><tr><td /><td target="F:GSF.TimeSeries.Transport.SecurityMode.Gateway">**Gateway**</td><td>2</td><td>Pre-shared key.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />