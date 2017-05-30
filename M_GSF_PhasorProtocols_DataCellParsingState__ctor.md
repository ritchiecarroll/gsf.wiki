# DataCellParsingState Constructor 
 

Creates a new <a href="T_GSF_PhasorProtocols_DataCellParsingState">DataCellParsingState</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public DataCellParsingState(
	<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> configurationCell,
	<a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>, <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>> createNewPhasorValue,
	<a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a>, <a href="T_GSF_PhasorProtocols_IFrequencyValue">IFrequencyValue</a>> createNewFrequencyValue,
	<a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IAnalogDefinition">IAnalogDefinition</a>, <a href="T_GSF_PhasorProtocols_IAnalogValue">IAnalogValue</a>> createNewAnalogValue,
	<a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IDigitalDefinition">IDigitalDefinition</a>, <a href="T_GSF_PhasorProtocols_IDigitalValue">IDigitalValue</a>> createNewDigitalValue
)
```

**VB**<br />
``` VB
Public Sub New ( 
	configurationCell As <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>,
	createNewPhasorValue As <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a>(Of <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>, <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>),
	createNewFrequencyValue As <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a>(Of <a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a>, <a href="T_GSF_PhasorProtocols_IFrequencyValue">IFrequencyValue</a>),
	createNewAnalogValue As <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a>(Of <a href="T_GSF_PhasorProtocols_IAnalogDefinition">IAnalogDefinition</a>, <a href="T_GSF_PhasorProtocols_IAnalogValue">IAnalogValue</a>),
	createNewDigitalValue As <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a>(Of <a href="T_GSF_PhasorProtocols_IDigitalDefinition">IDigitalDefinition</a>, <a href="T_GSF_PhasorProtocols_IDigitalValue">IDigitalValue</a>)
)
```

**C++**<br />
``` C++
public:
DataCellParsingState(
	<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>^ configurationCell, 
	<a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>^, <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>^>^ createNewPhasorValue, 
	<a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a>^, <a href="T_GSF_PhasorProtocols_IFrequencyValue">IFrequencyValue</a>^>^ createNewFrequencyValue, 
	<a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IAnalogDefinition">IAnalogDefinition</a>^, <a href="T_GSF_PhasorProtocols_IAnalogValue">IAnalogValue</a>^>^ createNewAnalogValue, 
	<a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IDigitalDefinition">IDigitalDefinition</a>^, <a href="T_GSF_PhasorProtocols_IDigitalValue">IDigitalValue</a>^>^ createNewDigitalValue
)
```

**F#**<br />
``` F#
new : 
        configurationCell : <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> * 
        createNewPhasorValue : <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>, <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>> * 
        createNewFrequencyValue : <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a>, <a href="T_GSF_PhasorProtocols_IFrequencyValue">IFrequencyValue</a>> * 
        createNewAnalogValue : <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IAnalogDefinition">IAnalogDefinition</a>, <a href="T_GSF_PhasorProtocols_IAnalogValue">IAnalogValue</a>> * 
        createNewDigitalValue : <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IDigitalDefinition">IDigitalDefinition</a>, <a href="T_GSF_PhasorProtocols_IDigitalValue">IDigitalValue</a>> -> DataCellParsingState
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.DataCellParsingState = function(configurationCell, createNewPhasorValue, createNewFrequencyValue, createNewAnalogValue, createNewDigitalValue);
```


#### Parameters
&nbsp;<dl><dt>configurationCell</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IConfigurationCell">GSF.PhasorProtocols.IConfigurationCell</a><br />Reference to the <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> associated with the <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> being parsed.</dd><dt>createNewPhasorValue</dt><dd>Type: <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">GSF.PhasorProtocols.CreateNewValueFunction</a>(<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>, <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>)<br />Reference to delegate to create new <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a> instances.</dd><dt>createNewFrequencyValue</dt><dd>Type: <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">GSF.PhasorProtocols.CreateNewValueFunction</a>(<a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a>, <a href="T_GSF_PhasorProtocols_IFrequencyValue">IFrequencyValue</a>)<br />Reference to delegate to create new <a href="T_GSF_PhasorProtocols_IFrequencyValue">IFrequencyValue</a> instances.</dd><dt>createNewAnalogValue</dt><dd>Type: <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">GSF.PhasorProtocols.CreateNewValueFunction</a>(<a href="T_GSF_PhasorProtocols_IAnalogDefinition">IAnalogDefinition</a>, <a href="T_GSF_PhasorProtocols_IAnalogValue">IAnalogValue</a>)<br />Reference to delegate to create new <a href="T_GSF_PhasorProtocols_IAnalogValue">IAnalogValue</a> instances.</dd><dt>createNewDigitalValue</dt><dd>Type: <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">GSF.PhasorProtocols.CreateNewValueFunction</a>(<a href="T_GSF_PhasorProtocols_IDigitalDefinition">IDigitalDefinition</a>, <a href="T_GSF_PhasorProtocols_IDigitalValue">IDigitalValue</a>)<br />Reference to delegate to create new <a href="T_GSF_PhasorProtocols_IDigitalValue">IDigitalValue</a> instances.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_DataCellParsingState">DataCellParsingState Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />