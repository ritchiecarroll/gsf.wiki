# ConfigurationCellCollection.TryGetByIDCode Method 
 

Attempts to get <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> with the specified ID code.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetByIDCode(
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> idCode,
	out <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> configurationCell
)
```

**VB**<br />
``` VB
Public Overridable Function TryGetByIDCode ( 
	idCode As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef configurationCell As <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetByIDCode(
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> idCode, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>^% configurationCell
)
```

**F#**<br />
``` F#
abstract TryGetByIDCode : 
        idCode : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> * 
        configurationCell : <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override TryGetByIDCode : 
        idCode : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> * 
        configurationCell : <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function TryGetByIDCode(idCode, configurationCell);
```


#### Parameters
&nbsp;<dl><dt>idCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The <a href="P_GSF_PhasorProtocols_IChannelCell_IDCode">IDCode</a> to find.</dd><dt>configurationCell</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IConfigurationCell">GSF.PhasorProtocols.IConfigurationCell</a><br />When this method returns, contains the <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> with the specified *idCode*, if found; otherwise, null is returned.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the <a href="T_GSF_PhasorProtocols_ConfigurationCellCollection">ConfigurationCellCollection</a> contains an element with the specified *idCode*; otherwise, `false`.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ConfigurationCellCollection">ConfigurationCellCollection Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />