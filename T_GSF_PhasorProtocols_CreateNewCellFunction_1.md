# CreateNewCellFunction(*T*) Delegate
 

Defines function signature for creating new <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a> objects.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public delegate T CreateNewCellFunction<T>(
	<a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a> parent,
	<a href="T_GSF_PhasorProtocols_IChannelFrameParsingState_1">IChannelFrameParsingState</a><T> state,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex,
	out <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> parsedLength
)
where T : <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a>

```

**VB**<br />
``` VB
Public Delegate Function CreateNewCellFunction(Of T As <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a>) ( 
	parent As <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>,
	state As <a href="T_GSF_PhasorProtocols_IChannelFrameParsingState_1">IChannelFrameParsingState</a>(Of T),
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	startIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef parsedLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As T
```

**C++**<br />
``` C++
generic<typename T>
where T : <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a>
public delegate T CreateNewCellFunction(
	<a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>^ parent, 
	<a href="T_GSF_PhasorProtocols_IChannelFrameParsingState_1">IChannelFrameParsingState</a><T>^ state, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>% parsedLength
)
```

**F#**<br />
``` F#
type CreateNewCellFunction = 
    delegate of 
        parent : <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a> * 
        state : <a href="T_GSF_PhasorProtocols_IChannelFrameParsingState_1">IChannelFrameParsingState</a><'T> * 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        startIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        parsedLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> byref -> 'T
```

**JavaScript**<br />
``` JavaScript
function(parent, state, index, buffer, startIndex, parsedLength);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IChannelFrame">GSF.PhasorProtocols.IChannelFrame</a><br />Reference to parent <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>.</dd><dt>state</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IChannelFrameParsingState_1">GSF.PhasorProtocols.IChannelFrameParsingState</a>(*T*)<br />Current parsing state of associated <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>.</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of cell within its collection.</dd><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Binary image to parse <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a> from.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Start index into *buffer* to begin parsing.</dd><dt>parsedLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Returns the total number of bytes parsed from *buffer*.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Specific <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a> type of object that gets created by referenced function.</dd></dl>

#### Return Value
Type: *T*<br />New <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a> object.

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />