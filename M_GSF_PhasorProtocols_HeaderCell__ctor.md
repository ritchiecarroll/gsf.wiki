# HeaderCell Constructor (IHeaderFrame, Byte)
 

Creates a new <a href="T_GSF_PhasorProtocols_HeaderCell">HeaderCell</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public HeaderCell(
	<a href="T_GSF_PhasorProtocols_IHeaderFrame">IHeaderFrame</a> parent,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> character
)
```

**VB**<br />
``` VB
Public Sub New ( 
	parent As <a href="T_GSF_PhasorProtocols_IHeaderFrame">IHeaderFrame</a>,
	character As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>
)
```

**C++**<br />
``` C++
public:
HeaderCell(
	<a href="T_GSF_PhasorProtocols_IHeaderFrame">IHeaderFrame</a>^ parent, 
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a> character
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_PhasorProtocols_IHeaderFrame">IHeaderFrame</a> * 
        character : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a> -> HeaderCell
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.HeaderCell = function(parent, character);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IHeaderFrame">GSF.PhasorProtocols.IHeaderFrame</a><br />A reference to the parent <a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a> for this <a href="T_GSF_PhasorProtocols_HeaderCell">HeaderCell</a>.</dd><dt>character</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a><br />ASCII character as a <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a> that represents this <a href="T_GSF_PhasorProtocols_HeaderCell">HeaderCell</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_HeaderCell">HeaderCell Class</a><br /><a href="Overload_GSF_PhasorProtocols_HeaderCell__ctor">HeaderCell Overload</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />