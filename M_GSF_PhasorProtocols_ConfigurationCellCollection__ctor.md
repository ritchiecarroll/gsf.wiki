# ConfigurationCellCollection Constructor (Int32, Boolean)
 

Creates a new <a href="T_GSF_PhasorProtocols_ConfigurationCellCollection">ConfigurationCellCollection</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ConfigurationCellCollection(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> lastValidIndex,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> constantCellLength
)
```

**VB**<br />
``` VB
Public Sub New ( 
	lastValidIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	constantCellLength As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
public:
ConfigurationCellCollection(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> lastValidIndex, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> constantCellLength
)
```

**F#**<br />
``` F#
new : 
        lastValidIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        constantCellLength : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> ConfigurationCellCollection
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.ConfigurationCellCollection = function(lastValidIndex, constantCellLength);
```


#### Parameters
&nbsp;<dl><dt>lastValidIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Last valid index for the collection (i.e., maximum count - 1).</dd><dt>constantCellLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Sets flag that determines if the lengths of <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> elements in this <a href="T_GSF_PhasorProtocols_ConfigurationCellCollection">ConfigurationCellCollection</a> are constant.</dd></dl>

## Remarks
*lastValidIndex* is used instead of maximum count so that maximum type values may be specified as needed. For example, if the protocol specifies a collection with a signed 16-bit maximum length you can specify <a href="http://msdn2.microsoft.com/en-us/library/36z0e09t" target="_blank">MaxValue</a> (i.e., 32,767) as the last valid index for the collection since total number of items supported would be 32,768.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ConfigurationCellCollection">ConfigurationCellCollection Class</a><br /><a href="Overload_GSF_PhasorProtocols_ConfigurationCellCollection__ctor">ConfigurationCellCollection Overload</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />