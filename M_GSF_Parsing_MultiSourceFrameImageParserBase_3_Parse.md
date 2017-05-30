# MultiSourceFrameImageParserBase(*TSourceIdentifier*, *TTypeIdentifier*, *TOutputType*).Parse Method (ISupportBinaryImage)
 

**Note: This API is now obsolete.**

Not implemented. Consumers should call the <a href="M_GSF_Parsing_MultiSourceFrameImageParserBase_3_Parse_1">Parse(TSourceIdentifier, ISupportBinaryImage)</a> method instead to make sure data source source ID gets tracked with data buffer.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)]
[<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("MultiSourceFrameImageParserBase requires consumers call Parse overload that takes data source identifier as an argument", 
	true)]
public override void Parse(
	<a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> image
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>
<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("MultiSourceFrameImageParserBase requires consumers call Parse overload that takes data source identifier as an argument", 
	true)>
Public Overrides Sub Parse ( 
	image As <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>::Never)]
[<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>(L"MultiSourceFrameImageParserBase requires consumers call Parse overload that takes data source identifier as an argument", 
	true)]
virtual void Parse(
	<a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>^ image
) override
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
[<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("MultiSourceFrameImageParserBase requires consumers call Parse overload that takes data source identifier as an argument", 
	true)>]
abstract Parse : 
        image : <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> -> unit 
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
[<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("MultiSourceFrameImageParserBase requires consumers call Parse overload that takes data source identifier as an argument", 
	true)>]
override Parse : 
        image : <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function Parse(image);
```


#### Parameters
&nbsp;<dl><dt>image</dt><dd>Type: <a href="T_GSF_Parsing_ISupportBinaryImage">GSF.Parsing.ISupportBinaryImage</a><br />A <a href="T_GSF_Parsing_ISupportBinaryImage">ISupportBinaryImage</a>.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/6byb74h9" target="_blank">NotImplementedException</a></td><td>This method should not be called directly.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase(TSourceIdentifier, TTypeIdentifier, TOutputType) Class</a><br /><a href="Overload_GSF_Parsing_MultiSourceFrameImageParserBase_3_Parse">Parse Overload</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />