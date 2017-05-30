# DataCellParsingState.CreateNewPhasorValue Property 
 

Gets reference to <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction(TDefinition, TValue)</a> delegate used to create new <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a> objects.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>, <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>> CreateNewPhasorValue { get; }
```

**VB**<br />
``` VB
Public Overridable ReadOnly Property CreateNewPhasorValue As <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a>(Of <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>, <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>)
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>^, <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>^>^ CreateNewPhasorValue {
	<a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>^, <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>^>^ get ();
}
```

**F#**<br />
``` F#
abstract CreateNewPhasorValue : <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>, <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>> with get
override CreateNewPhasorValue : <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a><<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>, <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>> with get
```

**JavaScript**<br />
``` JavaScript
function get_CreateNewPhasorValue();

```


#### Property Value
Type: <a href="T_GSF_PhasorProtocols_CreateNewValueFunction_2">CreateNewValueFunction</a>(<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>, <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>)

#### Implements
<a href="P_GSF_PhasorProtocols_IDataCellParsingState_CreateNewPhasorValue">IDataCellParsingState.CreateNewPhasorValue</a><br />

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_DataCellParsingState">DataCellParsingState Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />