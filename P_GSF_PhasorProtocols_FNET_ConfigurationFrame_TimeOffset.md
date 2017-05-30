# ConfigurationFrame.TimeOffset Property 
 

Gets or sets the time offset of F-NET device in <a href="T_GSF_Ticks">Ticks</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_FNET">GSF.PhasorProtocols.FNET</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Ticks">Ticks</a> TimeOffset { get; set; }
```

**VB**<br />
``` VB
Public Property TimeOffset As <a href="T_GSF_Ticks">Ticks</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="T_GSF_Ticks">Ticks</a> TimeOffset {
	<a href="T_GSF_Ticks">Ticks</a> get ();
	void set (<a href="T_GSF_Ticks">Ticks</a> value);
}
```

**F#**<br />
``` F#
member TimeOffset : <a href="T_GSF_Ticks">Ticks</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_TimeOffset();
function set_TimeOffset(value);
```


#### Property Value
Type: <a href="T_GSF_Ticks">Ticks</a>

## Remarks
F-NET devices normally report time in 11 seconds past real-time, this property defines the offset for this this artificial delay. Note that the parameter value is in ticks to allow a very high-resolution offset; 1 second = 10,000,000 ticks.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FNET_ConfigurationFrame">ConfigurationFrame Class</a><br /><a href="N_GSF_PhasorProtocols_FNET">GSF.PhasorProtocols.FNET Namespace</a><br />