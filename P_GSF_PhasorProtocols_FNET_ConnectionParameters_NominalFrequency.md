# ConnectionParameters.NominalFrequency Property 
 

Gets or sets the nominal <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> of this F-NET device.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_FNET">GSF.PhasorProtocols.FNET</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(typeof(<a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a>), "Hz60")]
public <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> NominalFrequency { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(GetType(<a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a>), "Hz60")>
Public Property NominalFrequency As <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(typeof(<a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a>), L"Hz60")]
property <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> NominalFrequency {
	<a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> get ();
	void set (<a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(typeof(<a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a>), "Hz60")>]
member NominalFrequency : <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_NominalFrequency();
function set_NominalFrequency(value);
```


#### Property Value
Type: <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FNET_ConnectionParameters">ConnectionParameters Class</a><br /><a href="N_GSF_PhasorProtocols_FNET">GSF.PhasorProtocols.FNET Namespace</a><br />