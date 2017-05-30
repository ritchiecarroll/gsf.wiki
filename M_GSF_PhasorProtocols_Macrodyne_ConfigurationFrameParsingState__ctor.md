# ConfigurationFrameParsingState Constructor 
 

Creates a new <a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationFrameParsingState">ConfigurationFrameParsingState</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ConfigurationFrameParsingState(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> parsedBinaryLength,
	<a href="T_GSF_PhasorProtocols_Macrodyne_HeaderFrame">HeaderFrame</a> headerFrame,
	<a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">CreateNewCellFunction</a><<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>> createNewCellFunction,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> trustHeaderLength,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> validateCheckSum
)
```

**VB**<br />
``` VB
Public Sub New ( 
	parsedBinaryLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	headerFrame As <a href="T_GSF_PhasorProtocols_Macrodyne_HeaderFrame">HeaderFrame</a>,
	createNewCellFunction As <a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">CreateNewCellFunction</a>(Of <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>),
	trustHeaderLength As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	validateCheckSum As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
public:
ConfigurationFrameParsingState(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> parsedBinaryLength, 
	<a href="T_GSF_PhasorProtocols_Macrodyne_HeaderFrame">HeaderFrame</a>^ headerFrame, 
	<a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">CreateNewCellFunction</a><<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>^>^ createNewCellFunction, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> trustHeaderLength, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> validateCheckSum
)
```

**F#**<br />
``` F#
new : 
        parsedBinaryLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        headerFrame : <a href="T_GSF_PhasorProtocols_Macrodyne_HeaderFrame">HeaderFrame</a> * 
        createNewCellFunction : <a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">CreateNewCellFunction</a><<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>> * 
        trustHeaderLength : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        validateCheckSum : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> ConfigurationFrameParsingState
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.Macrodyne.ConfigurationFrameParsingState = function(parsedBinaryLength, headerFrame, createNewCellFunction, trustHeaderLength, validateCheckSum);
```


#### Parameters
&nbsp;<dl><dt>parsedBinaryLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Binary length of the <a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationFrame">ConfigurationFrame</a> being parsed.</dd><dt>headerFrame</dt><dd>Type: <a href="T_GSF_PhasorProtocols_Macrodyne_HeaderFrame">GSF.PhasorProtocols.Macrodyne.HeaderFrame</a><br />Previously parsed header frame that contains needed station name.</dd><dt>createNewCellFunction</dt><dd>Type: <a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">GSF.PhasorProtocols.CreateNewCellFunction</a>(<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>)<br />Reference to delegate to create new <a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationCell">ConfigurationCell</a> instances.</dd><dt>trustHeaderLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if header lengths should be trusted over parsed byte count.</dd><dt>validateCheckSum</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if frame's check-sum should be validated.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationFrameParsingState">ConfigurationFrameParsingState Class</a><br /><a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne Namespace</a><br />