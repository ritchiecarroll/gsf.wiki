# MultiSourceFrameImageParserBase(*TSourceIdentifier*, *TTypeIdentifier*, *TOutputType*).Start Method (IEnumerable(Type))
 

Starts the data parser given the specified type implementations.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override void Start(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>> implementations
)
```

**VB**<br />
``` VB
Public Overrides Sub Start ( 
	implementations As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>)
)
```

**C++**<br />
``` C++
public:
virtual void Start(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^>^ implementations
) override
```

**F#**<br />
``` F#
abstract Start : 
        implementations : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>> -> unit 
override Start : 
        implementations : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>> -> unit 
```

**JavaScript**<br />
``` JavaScript
function Start(implementations);
```


#### Parameters
&nbsp;<dl><dt>implementations</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>)<br />Output type implementations to establish for the parser.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase(TSourceIdentifier, TTypeIdentifier, TOutputType) Class</a><br /><a href="Overload_GSF_Parsing_MultiSourceFrameImageParserBase_3_Start">Start Overload</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />