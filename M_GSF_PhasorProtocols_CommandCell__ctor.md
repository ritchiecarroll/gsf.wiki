# CommandCell Constructor (ICommandFrame, Byte)
 

Creates a new <a href="T_GSF_PhasorProtocols_CommandCell">CommandCell</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public CommandCell(
	<a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a> parent,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> extendedDataByte
)
```

**VB**<br />
``` VB
Public Sub New ( 
	parent As <a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a>,
	extendedDataByte As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>
)
```

**C++**<br />
``` C++
public:
CommandCell(
	<a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a>^ parent, 
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a> extendedDataByte
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a> * 
        extendedDataByte : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> -> CommandCell
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.CommandCell = function(parent, extendedDataByte);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_ICommandFrame">GSF.PhasorProtocols.ICommandFrame</a><br />A reference to the parent <a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a> for this <a href="T_GSF_PhasorProtocols_CommandCell">CommandCell</a>.</dd><dt>extendedDataByte</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />Extended data <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a> that represents this <a href="T_GSF_PhasorProtocols_CommandCell">CommandCell</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_CommandCell">CommandCell Class</a><br /><a href="Overload_GSF_PhasorProtocols_CommandCell__ctor">CommandCell Overload</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />