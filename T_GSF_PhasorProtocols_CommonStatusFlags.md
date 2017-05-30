# CommonStatusFlags Enumeration
 

Protocol independent common status flags enumeration.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum CommonStatusFlags
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>
Public Enumeration CommonStatusFlags
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum class CommonStatusFlags
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>]
type CommonStatusFlags
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.CommonStatusFlags = function();
GSF.PhasorProtocols.CommonStatusFlags.createEnum('GSF.PhasorProtocols.CommonStatusFlags', true);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.PhasorProtocols.CommonStatusFlags.DataDiscarded">**DataDiscarded**</td><td>1048576</td><td>Data was discarded from real-time stream due to late arrival (0 when not discarded, 1 when discarded).</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.CommonStatusFlags.DataIsValid">**DataIsValid**</td><td>524288</td><td>Data is valid (0 when device data is valid, 1 when invalid or device is in test mode).</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.CommonStatusFlags.SynchronizationIsValid">**SynchronizationIsValid**</td><td>262144</td><td>Synchronization is valid (0 when in device is in sync, 1 when it is not).</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.CommonStatusFlags.DataSortingType">**DataSortingType**</td><td>131072</td><td>Data sorting type, 0 by timestamp, 1 by arrival.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.CommonStatusFlags.DeviceError">**DeviceError**</td><td>65536</td><td>Device error (including configuration error), 0 when no error.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.CommonStatusFlags.ReservedFlags">**ReservedFlags**</td><td>4292870144</td><td>Reserved bits for future common flags, presently set to 0.</td></tr><tr><td /><td target="F:GSF.PhasorProtocols.CommonStatusFlags.NoFlags">**NoFlags**</td><td>0</td><td>No flags.</td></tr></table>

## Remarks

These flags are expected to exist in the high-word of a double-word flag set such that original word flags remain in-tact in low-word of double-word flag set.

Note that value being stored in a historian using a 32-bit single precision floating number value will only have castable conversion accuracy back to an unsigned 32-bit integer up to the 24th bit, so any bits used beyond Bit23 will be lossy.


## See Also


#### Reference
<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />