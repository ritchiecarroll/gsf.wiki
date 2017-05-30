# AnalogValueBase Constructor (IDataCell, IAnalogDefinition, Double)
 

Creates a new <a href="T_GSF_PhasorProtocols_AnalogValueBase">AnalogValueBase</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected AnalogValueBase(
	<a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> parent,
	<a href="T_GSF_PhasorProtocols_IAnalogDefinition">IAnalogDefinition</a> analogDefinition,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> value
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	parent As <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a>,
	analogDefinition As <a href="T_GSF_PhasorProtocols_IAnalogDefinition">IAnalogDefinition</a>,
	value As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
)
```

**C++**<br />
``` C++
protected:
AnalogValueBase(
	<a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a>^ parent, 
	<a href="T_GSF_PhasorProtocols_IAnalogDefinition">IAnalogDefinition</a>^ analogDefinition, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> value
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> * 
        analogDefinition : <a href="T_GSF_PhasorProtocols_IAnalogDefinition">IAnalogDefinition</a> * 
        value : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> AnalogValueBase
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.AnalogValueBase = function(parent, analogDefinition, value);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IDataCell">GSF.PhasorProtocols.IDataCell</a><br />The <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> parent of this <a href="T_GSF_PhasorProtocols_AnalogValueBase">AnalogValueBase</a>.</dd><dt>analogDefinition</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IAnalogDefinition">GSF.PhasorProtocols.IAnalogDefinition</a><br />The <a href="T_GSF_PhasorProtocols_IAnalogDefinition">IAnalogDefinition</a> associated with this <a href="T_GSF_PhasorProtocols_AnalogValueBase">AnalogValueBase</a>.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The floating point value that represents this <a href="T_GSF_PhasorProtocols_AnalogValueBase">AnalogValueBase</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_AnalogValueBase">AnalogValueBase Class</a><br /><a href="Overload_GSF_PhasorProtocols_AnalogValueBase__ctor">AnalogValueBase Overload</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />