# MultiSourceFrameImageParserBase(*TSourceIdentifier*, *TTypeIdentifier*, *TOutputType*).OnDataDiscarded Method 
 

Raises the <a href="E_GSF_Parsing_BinaryImageParserBase_DataDiscarded">DataDiscarded</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void OnDataDiscarded(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer
)
```

**VB**<br />
``` VB
Protected Overrides Sub OnDataDiscarded ( 
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
)
```

**C++**<br />
``` C++
protected:
virtual void OnDataDiscarded(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer
) override
```

**F#**<br />
``` F#
abstract OnDataDiscarded : 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] -> unit 
override OnDataDiscarded : 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnDataDiscarded(buffer);
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Source buffer that contains output that failed to parse.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase(TSourceIdentifier, TTypeIdentifier, TOutputType) Class</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />