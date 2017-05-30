# ConfigurationCellParsingState.CreateNewPhasorDefinition Property 
 

Gets reference to <a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction(T)</a> delegate used to create new <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a> objects.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction</a><<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>> CreateNewPhasorDefinition { get; }
```

**VB**<br />
``` VB
Public Overridable ReadOnly Property CreateNewPhasorDefinition As <a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction</a>(Of <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>)
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction</a><<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>^>^ CreateNewPhasorDefinition {
	<a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction</a><<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>^>^ get ();
}
```

**F#**<br />
``` F#
abstract CreateNewPhasorDefinition : <a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction</a><<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>> with get
override CreateNewPhasorDefinition : <a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction</a><<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>> with get
```

**JavaScript**<br />
``` JavaScript
function get_CreateNewPhasorDefinition();

```


#### Property Value
Type: <a href="T_GSF_PhasorProtocols_CreateNewDefinitionFunction_1">CreateNewDefinitionFunction</a>(<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>)

#### Implements
<a href="P_GSF_PhasorProtocols_IConfigurationCellParsingState_CreateNewPhasorDefinition">IConfigurationCellParsingState.CreateNewPhasorDefinition</a><br />

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ConfigurationCellParsingState">ConfigurationCellParsingState Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />