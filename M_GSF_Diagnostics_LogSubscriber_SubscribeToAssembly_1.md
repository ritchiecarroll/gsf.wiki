# LogSubscriber.SubscribeToAssembly Method (String, VerboseLevel)
 

Subscribes to the publisher of the specified assembly with the specified verbose level.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void SubscribeToAssembly(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> assemblyExpression,
	<a href="T_GSF_Diagnostics_VerboseLevel">VerboseLevel</a> level
)
```

**VB**<br />
``` VB
Public Sub SubscribeToAssembly ( 
	assemblyExpression As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	level As <a href="T_GSF_Diagnostics_VerboseLevel">VerboseLevel</a>
)
```

**C++**<br />
``` C++
public:
void SubscribeToAssembly(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ assemblyExpression, 
	<a href="T_GSF_Diagnostics_VerboseLevel">VerboseLevel</a> level
)
```

**F#**<br />
``` F#
member SubscribeToAssembly : 
        assemblyExpression : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        level : <a href="T_GSF_Diagnostics_VerboseLevel">VerboseLevel</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function SubscribeToAssembly(assemblyExpression, level);
```


#### Parameters
&nbsp;<dl><dt>assemblyExpression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />An expression of the name of an assembly. Must include a * or ? to be considered an expression.</dd><dt>level</dt><dd>Type: <a href="T_GSF_Diagnostics_VerboseLevel">GSF.Diagnostics.VerboseLevel</a><br />The level</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Diagnostics_LogSubscriber">LogSubscriber Class</a><br /><a href="Overload_GSF_Diagnostics_LogSubscriber_SubscribeToAssembly">SubscribeToAssembly Overload</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />