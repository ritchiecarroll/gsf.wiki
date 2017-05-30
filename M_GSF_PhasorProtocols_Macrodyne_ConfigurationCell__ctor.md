# ConfigurationCell Constructor (ConfigurationFrame, String)
 

Creates a new <a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationCell">ConfigurationCell</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ConfigurationCell(
	<a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationFrame">ConfigurationFrame</a> parent,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> deviceLabel = null
)
```

**VB**<br />
``` VB
Public Sub New ( 
	parent As <a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationFrame">ConfigurationFrame</a>,
	Optional deviceLabel As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing
)
```

**C++**<br />
``` C++
public:
ConfigurationCell(
	<a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationFrame">ConfigurationFrame</a>^ parent, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ deviceLabel = nullptr
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationFrame">ConfigurationFrame</a> * 
        ?deviceLabel : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
(* Defaults:
        let _deviceLabel = defaultArg deviceLabel null
*)
-> ConfigurationCell
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.Macrodyne.ConfigurationCell = function(parent, deviceLabel);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationFrame">GSF.PhasorProtocols.Macrodyne.ConfigurationFrame</a><br />The parent <a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationFrame">ConfigurationFrame</a> reference to use.</dd><dt>deviceLabel (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />INI section device label to use.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationCell">ConfigurationCell Class</a><br /><a href="Overload_GSF_PhasorProtocols_Macrodyne_ConfigurationCell__ctor">ConfigurationCell Overload</a><br /><a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne Namespace</a><br />