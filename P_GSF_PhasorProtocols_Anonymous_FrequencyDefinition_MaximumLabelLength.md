# FrequencyDefinition.MaximumLabelLength Property 
 

Gets the maximum length of the <a href="P_GSF_PhasorProtocols_ChannelDefinitionBase_Label">Label</a> of this <a href="T_GSF_PhasorProtocols_Anonymous_FrequencyDefinition">FrequencyDefinition</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Anonymous">GSF.PhasorProtocols.Anonymous</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> MaximumLabelLength { get; }
```

**VB**<br />
``` VB
Public Overrides ReadOnly Property MaximumLabelLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> MaximumLabelLength {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get () override;
}
```

**F#**<br />
``` F#
abstract MaximumLabelLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get
override MaximumLabelLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_MaximumLabelLength();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IChannelDefinition_MaximumLabelLength">IChannelDefinition.MaximumLabelLength</a><br />

## Remarks
This length is not restricted for anonymous protocol definitions.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_Anonymous_FrequencyDefinition">FrequencyDefinition Class</a><br /><a href="N_GSF_PhasorProtocols_Anonymous">GSF.PhasorProtocols.Anonymous Namespace</a><br />