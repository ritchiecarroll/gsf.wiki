# DataFrameParsingState Constructor 
 

Creates a new <a href="T_GSF_PhasorProtocols_BPAPDCstream_DataFrameParsingState">DataFrameParsingState</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public DataFrameParsingState(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> parsedBinaryLength,
	<a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> configurationFrame,
	<a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">CreateNewCellFunction</a><<a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a>> createNewCellFunction,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> trustHeaderLength,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> validateCheckSum
)
```

**VB**<br />
``` VB
Public Sub New ( 
	parsedBinaryLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	configurationFrame As <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>,
	createNewCellFunction As <a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">CreateNewCellFunction</a>(Of <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a>),
	trustHeaderLength As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	validateCheckSum As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
public:
DataFrameParsingState(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> parsedBinaryLength, 
	<a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>^ configurationFrame, 
	<a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">CreateNewCellFunction</a><<a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a>^>^ createNewCellFunction, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> trustHeaderLength, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> validateCheckSum
)
```

**F#**<br />
``` F#
new : 
        parsedBinaryLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        configurationFrame : <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> * 
        createNewCellFunction : <a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">CreateNewCellFunction</a><<a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a>> * 
        trustHeaderLength : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        validateCheckSum : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> DataFrameParsingState
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.BPAPDCstream.DataFrameParsingState = function(parsedBinaryLength, configurationFrame, createNewCellFunction, trustHeaderLength, validateCheckSum);
```


#### Parameters
&nbsp;<dl><dt>parsedBinaryLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Binary length of the <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a> being parsed.</dd><dt>configurationFrame</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IConfigurationFrame">GSF.PhasorProtocols.IConfigurationFrame</a><br />Reference to the <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> associated with the <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a> being parsed.</dd><dt>createNewCellFunction</dt><dd>Type: <a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">GSF.PhasorProtocols.CreateNewCellFunction</a>(<a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a>)<br />Reference to delegate to create new <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> instances.</dd><dt>trustHeaderLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if header lengths should be trusted over parsed byte count.</dd><dt>validateCheckSum</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if frame's check-sum should be validated.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_BPAPDCstream_DataFrameParsingState">DataFrameParsingState Class</a><br /><a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream Namespace</a><br />