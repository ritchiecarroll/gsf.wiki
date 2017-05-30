# Logger.CreateSubscriber Method 
 

Creates a <a href="T_GSF_Diagnostics_LogSubscriber">LogSubscriber</a>

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Diagnostics_LogSubscriber">LogSubscriber</a> CreateSubscriber(
	<a href="T_GSF_Diagnostics_VerboseLevel">VerboseLevel</a> level = <a href="T_GSF_Diagnostics_VerboseLevel">VerboseLevel</a>.None
)
```

**VB**<br />
``` VB
Public Shared Function CreateSubscriber ( 
	Optional level As <a href="T_GSF_Diagnostics_VerboseLevel">VerboseLevel</a> = <a href="T_GSF_Diagnostics_VerboseLevel">VerboseLevel</a>.None
) As <a href="T_GSF_Diagnostics_LogSubscriber">LogSubscriber</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Diagnostics_LogSubscriber">LogSubscriber</a>^ CreateSubscriber(
	<a href="T_GSF_Diagnostics_VerboseLevel">VerboseLevel</a> level = <a href="T_GSF_Diagnostics_VerboseLevel">VerboseLevel</a>::None
)
```

**F#**<br />
``` F#
static member CreateSubscriber : 
        ?level : <a href="T_GSF_Diagnostics_VerboseLevel">VerboseLevel</a> 
(* Defaults:
        let _level = defaultArg level <a href="T_GSF_Diagnostics_VerboseLevel">VerboseLevel</a>.None
*)
-> <a href="T_GSF_Diagnostics_LogSubscriber">LogSubscriber</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.Logger.CreateSubscriber = function(level);
```


#### Parameters
&nbsp;<dl><dt>level (Optional)</dt><dd>Type: <a href="T_GSF_Diagnostics_VerboseLevel">GSF.Diagnostics.VerboseLevel</a><br />\[Missing <param name="level"/> documentation for "M:GSF.Diagnostics.Logger.CreateSubscriber(GSF.Diagnostics.VerboseLevel)"\]</dd></dl>

#### Return Value
Type: <a href="T_GSF_Diagnostics_LogSubscriber">LogSubscriber</a><br />\[Missing <returns> documentation for "M:GSF.Diagnostics.Logger.CreateSubscriber(GSF.Diagnostics.VerboseLevel)"\]

## See Also


#### Reference
<a href="T_GSF_Diagnostics_Logger">Logger Class</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />