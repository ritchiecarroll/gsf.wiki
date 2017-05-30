# IClientSubscription.ConfirmBufferBlock Method 
 

Handles the confirmation message received from the subscriber to indicate that a buffer block was received.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
void ConfirmBufferBlock(
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> sequenceNumber
)
```

**VB**<br />
``` VB
Sub ConfirmBufferBlock ( 
	sequenceNumber As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
)
```

**C++**<br />
``` C++
void ConfirmBufferBlock(
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> sequenceNumber
)
```

**F#**<br />
``` F#
abstract ConfirmBufferBlock : 
        sequenceNumber : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function ConfirmBufferBlock(sequenceNumber);
```


#### Parameters
&nbsp;<dl><dt>sequenceNumber</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The sequence number of the buffer block.</dd></dl>

#### Return Value
Type: <br />A list of buffer block sequence numbers for blocks that need to be retransmitted.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription Interface</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />