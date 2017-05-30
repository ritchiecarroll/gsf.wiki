# ConfigurationCell Constructor (ConfigurationFrame, UInt16)
 

Creates a new <a href="T_GSF_PhasorProtocols_Anonymous_ConfigurationCell">ConfigurationCell</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Anonymous">GSF.PhasorProtocols.Anonymous</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ConfigurationCell(
	<a href="T_GSF_PhasorProtocols_Anonymous_ConfigurationFrame">ConfigurationFrame</a> parent,
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> idCode
)
```

**VB**<br />
``` VB
Public Sub New ( 
	parent As <a href="T_GSF_PhasorProtocols_Anonymous_ConfigurationFrame">ConfigurationFrame</a>,
	idCode As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>
)
```

**C++**<br />
``` C++
public:
ConfigurationCell(
	<a href="T_GSF_PhasorProtocols_Anonymous_ConfigurationFrame">ConfigurationFrame</a>^ parent, 
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> idCode
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_PhasorProtocols_Anonymous_ConfigurationFrame">ConfigurationFrame</a> * 
        idCode : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> -> ConfigurationCell
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.Anonymous.ConfigurationCell = function(parent, idCode);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_Anonymous_ConfigurationFrame">GSF.PhasorProtocols.Anonymous.ConfigurationFrame</a><br />The reference to parent <a href="T_GSF_PhasorProtocols_Anonymous_ConfigurationFrame">ConfigurationFrame</a> of this <a href="T_GSF_PhasorProtocols_Anonymous_ConfigurationCell">ConfigurationCell</a>.</dd><dt>idCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The numeric ID code for this <a href="T_GSF_PhasorProtocols_Anonymous_ConfigurationCell">ConfigurationCell</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_Anonymous_ConfigurationCell">ConfigurationCell Class</a><br /><a href="Overload_GSF_PhasorProtocols_Anonymous_ConfigurationCell__ctor">ConfigurationCell Overload</a><br /><a href="N_GSF_PhasorProtocols_Anonymous">GSF.PhasorProtocols.Anonymous Namespace</a><br />