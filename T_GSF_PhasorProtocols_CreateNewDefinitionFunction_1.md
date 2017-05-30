# CreateNewDefinitionFunction(*T*) Delegate
 

Defines function signature for creating new <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a> objects.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public delegate T CreateNewDefinitionFunction<T>(
	<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> parent,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex,
	out <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> parsedLength
)
where T : <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>

```

**VB**<br />
``` VB
Public Delegate Function CreateNewDefinitionFunction(Of T As <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>) ( 
	parent As <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>,
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	startIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef parsedLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As T
```

**C++**<br />
``` C++
generic<typename T>
where T : <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>
public delegate T CreateNewDefinitionFunction(
	<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>^ parent, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>% parsedLength
)
```

**F#**<br />
``` F#
type CreateNewDefinitionFunction = 
    delegate of 
        parent : <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> * 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        startIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        parsedLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> byref -> 'T
```

**JavaScript**<br />
``` JavaScript
function(parent, buffer, startIndex, parsedLength);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IConfigurationCell">GSF.PhasorProtocols.IConfigurationCell</a><br />Reference to parent <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>.</dd><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Binary image to parse <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a> from.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Start index into *buffer* to begin parsing.</dd><dt>parsedLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Returns the total number of bytes parsed from *buffer*.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Specific <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a> type of object that the CreateNewDefinitionFunction(T) creates.</dd></dl>

#### Return Value
Type: *T*<br />New <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a> object.

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />