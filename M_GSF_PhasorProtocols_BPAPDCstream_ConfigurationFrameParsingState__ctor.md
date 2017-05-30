# ConfigurationFrameParsingState Constructor 
 

Creates a new <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrameParsingState">ConfigurationFrameParsingState</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ConfigurationFrameParsingState(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> parsedBinaryLength,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> configurationFileName,
	<a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">CreateNewCellFunction</a><<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>> createNewCellFunction,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> trustHeaderLength,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> validateCheckSum
)
```

**VB**<br />
``` VB
Public Sub New ( 
	parsedBinaryLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	configurationFileName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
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
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ configurationFileName, 
	<a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">CreateNewCellFunction</a><<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>^>^ createNewCellFunction, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> trustHeaderLength, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> validateCheckSum
)
```

**F#**<br />
``` F#
new : 
        parsedBinaryLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        configurationFileName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        createNewCellFunction : <a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">CreateNewCellFunction</a><<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>> * 
        trustHeaderLength : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        validateCheckSum : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> ConfigurationFrameParsingState
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.BPAPDCstream.ConfigurationFrameParsingState = function(parsedBinaryLength, configurationFileName, createNewCellFunction, trustHeaderLength, validateCheckSum);
```


#### Parameters
&nbsp;<dl><dt>parsedBinaryLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Binary length of the <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrame">ConfigurationFrame</a> being parsed.</dd><dt>configurationFileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The required external BPA PDCstream INI based configuration file.</dd><dt>createNewCellFunction</dt><dd>Type: <a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">GSF.PhasorProtocols.CreateNewCellFunction</a>(<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>)<br />Reference to delegate to create new <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCell">ConfigurationCell</a> instances.</dd><dt>trustHeaderLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if header lengths should be trusted over parsed byte count.</dd><dt>validateCheckSum</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if frame's check-sum should be validated.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrameParsingState">ConfigurationFrameParsingState Class</a><br /><a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream Namespace</a><br />