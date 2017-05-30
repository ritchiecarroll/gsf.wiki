# FrameParser.ConfigurationFrame Property 
 

Gets or sets current <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> used for parsing <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a>'s encountered in the data stream from a device.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> ConfigurationFrame { get; set; }
```

**VB**<br />
``` VB
Public Overrides Property ConfigurationFrame As <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>^ ConfigurationFrame {
	<a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>^ get () override;
	void set (<a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>^ value) override;
}
```

**F#**<br />
``` F#
abstract ConfigurationFrame : <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> with get, set
override ConfigurationFrame : <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_ConfigurationFrame();
function set_ConfigurationFrame(value);
```


#### Property Value
Type: <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IFrameParser_ConfigurationFrame">IFrameParser.ConfigurationFrame</a><br />

## Remarks
If a <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> has been parsed, this will return a reference to the parsed frame. Consumer can manually assign a <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> to start parsing data if one has not been encountered in the stream.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_SelFastMessage_FrameParser">FrameParser Class</a><br /><a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage Namespace</a><br />