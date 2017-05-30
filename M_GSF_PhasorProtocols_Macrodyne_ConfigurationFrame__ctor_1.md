# ConfigurationFrame Constructor (OnlineDataFormatFlags, String, String, String)
 

Creates a new <a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationFrame">ConfigurationFrame</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ConfigurationFrame(
	<a href="T_GSF_PhasorProtocols_Macrodyne_OnlineDataFormatFlags">OnlineDataFormatFlags</a> onlineDataFormatFlags,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> unitID,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> configurationFileName = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> deviceLabel = null
)
```

**VB**<br />
``` VB
Public Sub New ( 
	onlineDataFormatFlags As <a href="T_GSF_PhasorProtocols_Macrodyne_OnlineDataFormatFlags">OnlineDataFormatFlags</a>,
	unitID As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional configurationFileName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional deviceLabel As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing
)
```

**C++**<br />
``` C++
public:
ConfigurationFrame(
	<a href="T_GSF_PhasorProtocols_Macrodyne_OnlineDataFormatFlags">OnlineDataFormatFlags</a> onlineDataFormatFlags, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ unitID, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ configurationFileName = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ deviceLabel = nullptr
)
```

**F#**<br />
``` F#
new : 
        onlineDataFormatFlags : <a href="T_GSF_PhasorProtocols_Macrodyne_OnlineDataFormatFlags">OnlineDataFormatFlags</a> * 
        unitID : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?configurationFileName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?deviceLabel : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
(* Defaults:
        let _configurationFileName = defaultArg configurationFileName null
        let _deviceLabel = defaultArg deviceLabel null
*)
-> ConfigurationFrame
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.Macrodyne.ConfigurationFrame = function(onlineDataFormatFlags, unitID, configurationFileName, deviceLabel);
```


#### Parameters
&nbsp;<dl><dt>onlineDataFormatFlags</dt><dd>Type: <a href="T_GSF_PhasorProtocols_Macrodyne_OnlineDataFormatFlags">GSF.PhasorProtocols.Macrodyne.OnlineDataFormatFlags</a><br />Online data format flags to use in this Macrodyne <a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationFrame">ConfigurationFrame</a>.</dd><dt>unitID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />8 character unit ID to use in this Macrodyne <a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationFrame">ConfigurationFrame</a>.</dd><dt>configurationFileName (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />INI configuration file name, if specified.</dd><dt>deviceLabel (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />INI section name.</dd></dl>

## Remarks
This constructor is used by a consumer to generate a Macrodyne configuration frame.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationFrame">ConfigurationFrame Class</a><br /><a href="Overload_GSF_PhasorProtocols_Macrodyne_ConfigurationFrame__ctor">ConfigurationFrame Overload</a><br /><a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne Namespace</a><br />