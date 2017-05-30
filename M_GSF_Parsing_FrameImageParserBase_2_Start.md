# FrameImageParserBase(*TTypeIdentifier*, *TOutputType*).Start Method 
 

Start the data parser.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override void Start()
```

**VB**<br />
``` VB
Public Overrides Sub Start
```

**C++**<br />
``` C++
public:
virtual void Start() override
```

**F#**<br />
``` F#
abstract Start : unit -> unit 
override Start : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function Start();
```


#### Implements
<a href="M_GSF_Parsing_IBinaryImageParser_Start">IBinaryImageParser.Start()</a><br /><a href="M_GSF_Parsing_IBinaryImageParser_Start">IBinaryImageParser.Start()</a><br />

## Remarks
This overload loads public types from assemblies in the application binaries directory that implement the parser's output type.

## See Also


#### Reference
<a href="T_GSF_Parsing_FrameImageParserBase_2">FrameImageParserBase(TTypeIdentifier, TOutputType) Class</a><br /><a href="Overload_GSF_Parsing_FrameImageParserBase_2_Start">Start Overload</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />