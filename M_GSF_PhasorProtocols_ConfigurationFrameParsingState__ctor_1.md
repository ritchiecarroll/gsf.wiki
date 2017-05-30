# ConfigurationFrameParsingState Constructor (Int32, CreateNewCellFunction(IConfigurationCell), Boolean, Boolean, Int32)
 

Creates a new <a href="T_GSF_PhasorProtocols_ConfigurationFrameParsingState">ConfigurationFrameParsingState</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ConfigurationFrameParsingState(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> parsedBinaryLength,
	<a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">CreateNewCellFunction</a><<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>> createNewCellFunction,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> trustHeaderLength,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> validateCheckSum,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> cellCount
)
```

**VB**<br />
``` VB
Public Sub New ( 
	parsedBinaryLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	createNewCellFunction As <a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">CreateNewCellFunction</a>(Of <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>),
	trustHeaderLength As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	validateCheckSum As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	cellCount As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
ConfigurationFrameParsingState(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> parsedBinaryLength, 
	<a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">CreateNewCellFunction</a><<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>^>^ createNewCellFunction, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> trustHeaderLength, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> validateCheckSum, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> cellCount
)
```

**F#**<br />
``` F#
new : 
        parsedBinaryLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        createNewCellFunction : <a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">CreateNewCellFunction</a><<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>> * 
        trustHeaderLength : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        validateCheckSum : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        cellCount : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> ConfigurationFrameParsingState
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.ConfigurationFrameParsingState = function(parsedBinaryLength, createNewCellFunction, trustHeaderLength, validateCheckSum, cellCount);
```


#### Parameters
&nbsp;<dl><dt>parsedBinaryLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Binary length of the <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> being parsed.</dd><dt>createNewCellFunction</dt><dd>Type: <a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">GSF.PhasorProtocols.CreateNewCellFunction</a>(<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>)<br />Reference to delegate to create new <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> instances.</dd><dt>trustHeaderLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if header lengths should be trusted over parsed byte count.</dd><dt>validateCheckSum</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if frame's check-sum should be validated.</dd><dt>cellCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of cells that exist in the frame to be parsed.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ConfigurationFrameParsingState">ConfigurationFrameParsingState Class</a><br /><a href="Overload_GSF_PhasorProtocols_ConfigurationFrameParsingState__ctor">ConfigurationFrameParsingState Overload</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />