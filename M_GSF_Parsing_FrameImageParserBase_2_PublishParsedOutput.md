# FrameImageParserBase(*TTypeIdentifier*, *TOutputType*).PublishParsedOutput Method <a href="T_GSF_Collections_AsyncQueue_1">AsyncQueue(T)</a> handler used to publish queued outputs.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void PublishParsedOutput(
	<a href="T_GSF_EventArgs_1">EventArgs</a><TOutputType> outputArgs
)
```

**VB**<br />
``` VB
Protected Overridable Sub PublishParsedOutput ( 
	outputArgs As <a href="T_GSF_EventArgs_1">EventArgs</a>(Of TOutputType)
)
```

**C++**<br />
``` C++
protected:
virtual void PublishParsedOutput(
	<a href="T_GSF_EventArgs_1">EventArgs</a><TOutputType>^ outputArgs
)
```

**F#**<br />
``` F#
abstract PublishParsedOutput : 
        outputArgs : <a href="T_GSF_EventArgs_1">EventArgs</a><'TOutputType> -> unit 
override PublishParsedOutput : 
        outputArgs : <a href="T_GSF_EventArgs_1">EventArgs</a><'TOutputType> -> unit 
```

**JavaScript**<br />
``` JavaScript
function PublishParsedOutput(outputArgs);
```


#### Parameters
&nbsp;<dl><dt>outputArgs</dt><dd>Type: <a href="T_GSF_EventArgs_1">GSF.EventArgs</a>(<a href="T_GSF_Parsing_FrameImageParserBase_2">*TOutputType*</a>)<br />Event args containing new output to publish.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Parsing_FrameImageParserBase_2">FrameImageParserBase(TTypeIdentifier, TOutputType) Class</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />