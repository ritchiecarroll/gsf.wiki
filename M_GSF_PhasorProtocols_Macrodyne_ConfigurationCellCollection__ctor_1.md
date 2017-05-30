# ConfigurationCellCollection Constructor (Int32)
 

Creates a new <a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationCellCollection">ConfigurationCellCollection</a> with alternate maximum cell count.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ConfigurationCellCollection(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> lastValidIndex
)
```

**VB**<br />
``` VB
Public Sub New ( 
	lastValidIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
ConfigurationCellCollection(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> lastValidIndex
)
```

**F#**<br />
``` F#
new : 
        lastValidIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> ConfigurationCellCollection
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.Macrodyne.ConfigurationCellCollection = function(lastValidIndex);
```


#### Parameters
&nbsp;<dl><dt>lastValidIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Last valid index for the collection (i.e., maximum count - 1).</dd></dl>

## Remarks
*lastValidIndex* is used instead of maximum count so that maximum type values may be specified as needed. For example, if the protocol specifies a collection with a signed 16-bit maximum length you can specify <a href="http://msdn2.microsoft.com/en-us/library/36z0e09t" target="_blank">MaxValue</a> (i.e., 32,767) as the last valid index for the collection since total number of items supported would be 32,768.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationCellCollection">ConfigurationCellCollection Class</a><br /><a href="Overload_GSF_PhasorProtocols_Macrodyne_ConfigurationCellCollection__ctor">ConfigurationCellCollection Overload</a><br /><a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne Namespace</a><br />