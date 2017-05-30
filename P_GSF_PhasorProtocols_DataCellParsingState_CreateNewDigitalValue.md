# DataCellParsingState.CreateNewDigitalValue Property 
 

Gets reference to <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction(TDefinition, TValue)</a> delegate used to create new <a href="T_GSF_PhasorProtocols_IDigitalValue">IDigitalValue</a> objects.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IDigitalDefinition">IDigitalDefinition</a>, <a href="T_GSF_PhasorProtocols_IDigitalValue">IDigitalValue</a>> CreateNewDigitalValue { get; }
```

**VB**<br />
``` VB
Public Overridable ReadOnly Property CreateNewDigitalValue As <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a>(Of <a href="T_GSF_PhasorProtocols_IDigitalDefinition">IDigitalDefinition</a>, <a href="T_GSF_PhasorProtocols_IDigitalValue">IDigitalValue</a>)
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IDigitalDefinition">IDigitalDefinition</a>^, <a href="T_GSF_PhasorProtocols_IDigitalValue">IDigitalValue</a>^>^ CreateNewDigitalValue {
	<a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IDigitalDefinition">IDigitalDefinition</a>^, <a href="T_GSF_PhasorProtocols_IDigitalValue">IDigitalValue</a>^>^ get ();
}
```

**F#**<br />
``` F#
abstract CreateNewDigitalValue : <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IDigitalDefinition">IDigitalDefinition</a>, <a href="T_GSF_PhasorProtocols_IDigitalValue">IDigitalValue</a>> with get
override CreateNewDigitalValue : <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IDigitalDefinition">IDigitalDefinition</a>, <a href="T_GSF_PhasorProtocols_IDigitalValue">IDigitalValue</a>> with get
```

**JavaScript**<br />
``` JavaScript
function get_CreateNewDigitalValue();

```


#### Property Value
Type: <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a>(<a href="T_GSF_PhasorProtocols_IDigitalDefinition">IDigitalDefinition</a>, <a href="T_GSF_PhasorProtocols_IDigitalValue">IDigitalValue</a>)

#### Implements
<a href="P_GSF_PhasorProtocols_IDataCellParsingState_CreateNewDigitalValue">IDataCellParsingState.CreateNewDigitalValue</a><br />

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_DataCellParsingState">DataCellParsingState Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />