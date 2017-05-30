# ISupportFrameImage(*TTypeIdentifier*).CommonHeader Property 
 

Gets or sets current <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader(TTypeIdentifier)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><TTypeIdentifier> CommonHeader { get; set; }
```

**VB**<br />
``` VB
Property CommonHeader As <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a>(Of TTypeIdentifier)
	Get
	Set
```

**C++**<br />
``` C++
property <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><TTypeIdentifier>^ CommonHeader {
	<a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><TTypeIdentifier>^ get ();
	void set (<a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><TTypeIdentifier>^ value);
}
```

**F#**<br />
``` F#
abstract CommonHeader : <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><'TTypeIdentifier> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_CommonHeader();
function set_CommonHeader(value);
```


#### Property Value
Type: <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a>(<a href="T_GSF_Parsing_ISupportFrameImage_1">*TTypeIdentifier*</a>)

## Remarks
If used, this will need to be set before call to <a href="M_GSF_Parsing_ISupportBinaryImage_ParseBinaryImage">ParseBinaryImage(Byte[], Int32, Int32)</a>.

## See Also


#### Reference
<a href="T_GSF_Parsing_ISupportFrameImage_1">ISupportFrameImage(TTypeIdentifier) Interface</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />