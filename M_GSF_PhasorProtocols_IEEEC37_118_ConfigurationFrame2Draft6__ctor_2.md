# ConfigurationFrame2Draft6 Constructor (UInt32, UInt16, Ticks, UInt16)
 

Creates a new <a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame2Draft6">ConfigurationFrame2Draft6</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEEEC37_118">GSF.PhasorProtocols.IEEEC37_118</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ConfigurationFrame2Draft6(
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> timebase,
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> idCode,
	<a href="T_GSF_Ticks">Ticks</a> timestamp,
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> frameRate
)
```

**VB**<br />
``` VB
Public Sub New ( 
	timebase As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>,
	idCode As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>,
	timestamp As <a href="T_GSF_Ticks">Ticks</a>,
	frameRate As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>
)
```

**C++**<br />
``` C++
public:
ConfigurationFrame2Draft6(
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> timebase, 
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> idCode, 
	<a href="T_GSF_Ticks">Ticks</a> timestamp, 
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> frameRate
)
```

**F#**<br />
``` F#
new : 
        timebase : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> * 
        idCode : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> * 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> * 
        frameRate : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> -> ConfigurationFrame2Draft6
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEEEC37_118.ConfigurationFrame2Draft6 = function(timebase, idCode, timestamp, frameRate);
```


#### Parameters
&nbsp;<dl><dt>timebase</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />Timebase to use for fraction second resolution.</dd><dt>idCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The ID code of this <a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame2Draft6">ConfigurationFrame2Draft6</a>.</dd><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />The exact timestamp, in <a href="T_GSF_Ticks">Ticks</a>, of the data represented by this <a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame2Draft6">ConfigurationFrame2Draft6</a>.</dd><dt>frameRate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The defined frame rate of this <a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame2Draft6">ConfigurationFrame2Draft6</a>.</dd></dl>

## Remarks
This constructor is used by a consumer to generate an IEEE C37.118 draft 6 configuration frame, type 2.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame2Draft6">ConfigurationFrame2Draft6 Class</a><br /><a href="Overload_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame2Draft6__ctor">ConfigurationFrame2Draft6 Overload</a><br /><a href="N_GSF_PhasorProtocols_IEEEC37_118">GSF.PhasorProtocols.IEEEC37_118 Namespace</a><br />