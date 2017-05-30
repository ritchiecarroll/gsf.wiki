# ConfigurationCellParsingState Constructor 
 

Creates a new <a href="T_GSF_PhasorProtocols_ConfigurationCellParsingState">ConfigurationCellParsingState</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ConfigurationCellParsingState(
	<a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction</a><<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>> createNewPhasorDefinition,
	<a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction</a><<a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a>> createNewFrequencyDefinition,
	<a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction</a><<a href="T_GSF_PhasorProtocols_IAnalogDefinition">IAnalogDefinition</a>> createNewAnalogDefinition,
	<a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction</a><<a href="T_GSF_PhasorProtocols_IDigitalDefinition">IDigitalDefinition</a>> createNewDigitalDefinition
)
```

**VB**<br />
``` VB
Public Sub New ( 
	createNewPhasorDefinition As <a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction</a>(Of <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>),
	createNewFrequencyDefinition As <a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction</a>(Of <a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a>),
	createNewAnalogDefinition As <a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction</a>(Of <a href="T_GSF_PhasorProtocols_IAnalogDefinition">IAnalogDefinition</a>),
	createNewDigitalDefinition As <a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction</a>(Of <a href="T_GSF_PhasorProtocols_IDigitalDefinition">IDigitalDefinition</a>)
)
```

**C++**<br />
``` C++
public:
ConfigurationCellParsingState(
	<a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction</a><<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>^>^ createNewPhasorDefinition, 
	<a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction</a><<a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a>^>^ createNewFrequencyDefinition, 
	<a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction</a><<a href="T_GSF_PhasorProtocols_IAnalogDefinition">IAnalogDefinition</a>^>^ createNewAnalogDefinition, 
	<a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction</a><<a href="T_GSF_PhasorProtocols_IDigitalDefinition">IDigitalDefinition</a>^>^ createNewDigitalDefinition
)
```

**F#**<br />
``` F#
new : 
        createNewPhasorDefinition : <a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction</a><<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>> * 
        createNewFrequencyDefinition : <a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction</a><<a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a>> * 
        createNewAnalogDefinition : <a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction</a><<a href="T_GSF_PhasorProtocols_IAnalogDefinition">IAnalogDefinition</a>> * 
        createNewDigitalDefinition : <a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction</a><<a href="T_GSF_PhasorProtocols_IDigitalDefinition">IDigitalDefinition</a>> -> ConfigurationCellParsingState
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.ConfigurationCellParsingState = function(createNewPhasorDefinition, createNewFrequencyDefinition, createNewAnalogDefinition, createNewDigitalDefinition);
```


#### Parameters
&nbsp;<dl><dt>createNewPhasorDefinition</dt><dd>Type: <a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">GSF.PhasorProtocols.CreateNewDefinitionFunction</a>(<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>)<br />Reference to delegate to create new <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a> instances.</dd><dt>createNewFrequencyDefinition</dt><dd>Type: <a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">GSF.PhasorProtocols.CreateNewDefinitionFunction</a>(<a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a>)<br />Reference to delegate to create new <a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a> instances.</dd><dt>createNewAnalogDefinition</dt><dd>Type: <a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">GSF.PhasorProtocols.CreateNewDefinitionFunction</a>(<a href="T_GSF_PhasorProtocols_IAnalogDefinition">IAnalogDefinition</a>)<br />Reference to delegate to create new <a href="T_GSF_PhasorProtocols_IAnalogDefinition">IAnalogDefinition</a> instances.</dd><dt>createNewDigitalDefinition</dt><dd>Type: <a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">GSF.PhasorProtocols.CreateNewDefinitionFunction</a>(<a href="T_GSF_PhasorProtocols_IDigitalDefinition">IDigitalDefinition</a>)<br />Reference to delegate to create new <a href="T_GSF_PhasorProtocols_IDigitalDefinition">IDigitalDefinition</a> instances.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ConfigurationCellParsingState">ConfigurationCellParsingState Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />