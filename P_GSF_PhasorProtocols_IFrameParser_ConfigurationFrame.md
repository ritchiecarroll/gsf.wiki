# IFrameParser.ConfigurationFrame Property 
 

Gets or sets current <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> used for parsing <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a>'s encountered in the data stream from a device.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> ConfigurationFrame { get; set; }
```

**VB**<br />
``` VB
Property ConfigurationFrame As <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>
	Get
	Set
```

**C++**<br />
``` C++
property <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>^ ConfigurationFrame {
	<a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>^ get ();
	void set (<a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>^ value);
}
```

**F#**<br />
``` F#
abstract ConfigurationFrame : <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ConfigurationFrame();
function set_ConfigurationFrame(value);
```


#### Property Value
Type: <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>

## Remarks
If a <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> has been parsed, this will return a reference to the parsed frame. Consumer can manually assign a <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> to start parsing data if one has not been encountered in the stream.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IFrameParser">IFrameParser Interface</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />