# DataCellParsingState.CreateNewFrequencyValue Property 
 

Gets reference to <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction(TDefinition, TValue)</a> delegate used to create new <a href="T_GSF_PhasorProtocols_IFrequencyValue">IFrequencyValue</a> objects.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a>, <a href="T_GSF_PhasorProtocols_IFrequencyValue">IFrequencyValue</a>> CreateNewFrequencyValue { get; }
```

**VB**<br />
``` VB
Public Overridable ReadOnly Property CreateNewFrequencyValue As <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a>(Of <a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a>, <a href="T_GSF_PhasorProtocols_IFrequencyValue">IFrequencyValue</a>)
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a>^, <a href="T_GSF_PhasorProtocols_IFrequencyValue">IFrequencyValue</a>^>^ CreateNewFrequencyValue {
	<a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a>^, <a href="T_GSF_PhasorProtocols_IFrequencyValue">IFrequencyValue</a>^>^ get ();
}
```

**F#**<br />
``` F#
abstract CreateNewFrequencyValue : <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a>, <a href="T_GSF_PhasorProtocols_IFrequencyValue">IFrequencyValue</a>> with get
override CreateNewFrequencyValue : <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a>, <a href="T_GSF_PhasorProtocols_IFrequencyValue">IFrequencyValue</a>> with get
```

**JavaScript**<br />
``` JavaScript
function get_CreateNewFrequencyValue();

```


#### Property Value
Type: <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a>(<a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a>, <a href="T_GSF_PhasorProtocols_IFrequencyValue">IFrequencyValue</a>)

#### Implements
<a href="P_GSF_PhasorProtocols_IDataCellParsingState_CreateNewFrequencyValue">IDataCellParsingState.CreateNewFrequencyValue</a><br />

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_DataCellParsingState">DataCellParsingState Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />