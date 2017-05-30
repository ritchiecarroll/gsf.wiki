# ConfigurationFrame Constructor (UInt64, Ticks, UInt16)
 

Creates a new <a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationFrame">ConfigurationFrame</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEEE1344">GSF.PhasorProtocols.IEEE1344</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ConfigurationFrame(
	<a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">ulong</a> idCode,
	<a href="T_GSF_Ticks">Ticks</a> timestamp,
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> frameRate
)
```

**VB**<br />
``` VB
Public Sub New ( 
	idCode As <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">ULong</a>,
	timestamp As <a href="T_GSF_Ticks">Ticks</a>,
	frameRate As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>
)
```

**C++**<br />
``` C++
public:
ConfigurationFrame(
	<a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">unsigned long long</a> idCode, 
	<a href="T_GSF_Ticks">Ticks</a> timestamp, 
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> frameRate
)
```

**F#**<br />
``` F#
new : 
        idCode : <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">uint64</a> * 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> * 
        frameRate : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> -> ConfigurationFrame
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEEE1344.ConfigurationFrame = function(idCode, timestamp, frameRate);
```


#### Parameters
&nbsp;<dl><dt>idCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">System.UInt64</a><br />The ID code of this <a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationFrame">ConfigurationFrame</a>.</dd><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />The exact timestamp, in <a href="T_GSF_Ticks">Ticks</a>, of the data represented by this <a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationFrame">ConfigurationFrame</a>.</dd><dt>frameRate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The defined frame rate of this <a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationFrame">ConfigurationFrame</a>.</dd></dl>

## Remarks
This constructor is used by a consumer to generate an IEEE 1344 configuration frame.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationFrame">ConfigurationFrame Class</a><br /><a href="Overload_GSF_PhasorProtocols_IEEE1344_ConfigurationFrame__ctor">ConfigurationFrame Overload</a><br /><a href="N_GSF_PhasorProtocols_IEEE1344">GSF.PhasorProtocols.IEEE1344 Namespace</a><br />