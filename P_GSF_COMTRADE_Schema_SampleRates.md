# Schema.SampleRates Property 
 

Gets or sets sampling rates of this <a href="T_GSF_COMTRADE_Schema">Schema</a>. A file of phasor data will normally be made using a single sampling rate, so this will usually be 1.

**Namespace:**&nbsp;<a href="N_GSF_COMTRADE">GSF.COMTRADE</a><br />**Assembly:**&nbsp;GSF.COMTRADE (in GSF.COMTRADE.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_COMTRADE_SampleRate">SampleRate</a>[] SampleRates { get; set; }
```

**VB**<br />
``` VB
Public Property SampleRates As <a href="T_GSF_COMTRADE_SampleRate">SampleRate</a>()
	Get
	Set
```

**C++**<br />
``` C++
public:
property array<<a href="T_GSF_COMTRADE_SampleRate">SampleRate</a>>^ SampleRates {
	array<<a href="T_GSF_COMTRADE_SampleRate">SampleRate</a>>^ get ();
	void set (array<<a href="T_GSF_COMTRADE_SampleRate">SampleRate</a>>^ value);
}
```

**F#**<br />
``` F#
member SampleRates : <a href="T_GSF_COMTRADE_SampleRate">SampleRate</a>[] with get, set

```

**JavaScript**<br />
``` JavaScript
function get_SampleRates();
function set_SampleRates(value);
```


#### Property Value
Type: <a href="T_GSF_COMTRADE_SampleRate">SampleRate</a>[]

## See Also


#### Reference
<a href="T_GSF_COMTRADE_Schema">Schema Class</a><br /><a href="N_GSF_COMTRADE">GSF.COMTRADE Namespace</a><br />