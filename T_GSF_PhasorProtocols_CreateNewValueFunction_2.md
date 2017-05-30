# CreateNewValueFunction(*TDefinition*, *TValue*) Delegate
 

Defines function signature for creating new <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue(T)</a> objects.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public delegate TValue CreateNewValueFunction<TDefinition, TValue>(
	<a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> parent,
	TDefinition definition,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex,
	out <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> parsedLength
)
where TDefinition : <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>
where TValue : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue</a><TDefinition>

```

**VB**<br />
``` VB
Public Delegate Function CreateNewValueFunction(Of TDefinition As <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>, TValue As {<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue</a>(Of TDefinition)}) ( 
	parent As <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a>,
	definition As TDefinition,
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	startIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef parsedLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As TValue
```

**C++**<br />
``` C++
generic<typename TDefinition, typename TValue>
where TDefinition : <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>
where TValue : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue</a><TDefinition>
public delegate TValue CreateNewValueFunction(
	<a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a>^ parent, 
	TDefinition definition, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>% parsedLength
)
```

**F#**<br />
``` F#
type CreateNewValueFunction = 
    delegate of 
        parent : <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> * 
        definition : 'TDefinition * 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        startIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        parsedLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> byref -> 'TValue
```

**JavaScript**<br />
``` JavaScript
function(parent, definition, buffer, startIndex, parsedLength);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IDataCell">GSF.PhasorProtocols.IDataCell</a><br />Reference to parent <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a>.</dd><dt>definition</dt><dd>Type: *TDefinition*<br />Refrence to associated <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a> object.</dd><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Binary image to parse <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue(T)</a> from.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Start index into *buffer* to begin parsing.</dd><dt>parsedLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Returns the total number of bytes parsed from *buffer*.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TDefinition</dt><dd>Specific <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a> type that the <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue(T)</a> references.</dd><dt>TValue</dt><dd>Specific <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue(T)</a> type that the CreateNewValueFunction(TDefinition, TValue) creates.</dd></dl>

#### Return Value
Type: *TValue*<br />New <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue(T)</a> object.

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />