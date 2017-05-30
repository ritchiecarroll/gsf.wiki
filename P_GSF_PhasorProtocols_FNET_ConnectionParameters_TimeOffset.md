# ConnectionParameters.TimeOffset Property 
 

Gets or sets time offset of the F-NET device in <a href="T_GSF_Ticks">Ticks</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_FNET">GSF.PhasorProtocols.FNET</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(110000000)]
public <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> TimeOffset { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(110000000)>
Public Property TimeOffset As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(110000000)]
property <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> TimeOffset {
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(110000000)>]
member TimeOffset : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_TimeOffset();
function set_TimeOffset(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a>

## Remarks
F-NET devices normally report time in 11 seconds past real-time, this property defines the offset for this this artificial delay. Note that the parameter value is in ticks to allow a very high-resolution offset; 1 second = 10,000,000 ticks.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FNET_ConnectionParameters">ConnectionParameters Class</a><br /><a href="N_GSF_PhasorProtocols_FNET">GSF.PhasorProtocols.FNET Namespace</a><br />