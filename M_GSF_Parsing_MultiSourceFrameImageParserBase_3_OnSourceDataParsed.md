# MultiSourceFrameImageParserBase(*TSourceIdentifier*, *TTypeIdentifier*, *TOutputType*).OnSourceDataParsed Method 
 

Raises the <a href="E_GSF_Parsing_MultiSourceFrameImageParserBase_3_SourceDataParsed">SourceDataParsed</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnSourceDataParsed(
	TSourceIdentifier source,
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><TOutputType> output
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnSourceDataParsed ( 
	source As TSourceIdentifier,
	output As <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of TOutputType)
)
```

**C++**<br />
``` C++
protected:
virtual void OnSourceDataParsed(
	TSourceIdentifier source, 
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><TOutputType>^ output
)
```

**F#**<br />
``` F#
abstract OnSourceDataParsed : 
        source : 'TSourceIdentifier * 
        output : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><'TOutputType> -> unit 
override OnSourceDataParsed : 
        source : 'TSourceIdentifier * 
        output : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><'TOutputType> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnSourceDataParsed(source, output);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">*TSourceIdentifier*</a><br />Identifier for the data source.</dd><dt>output</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">System.Collections.Generic.IList</a>(<a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">*TOutputType*</a>)<br />The objects that were deserialized from binary images from the *source* data stream.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase(TSourceIdentifier, TTypeIdentifier, TOutputType) Class</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />