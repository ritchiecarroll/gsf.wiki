# PhasorValueBase Constructor (IDataCell, IPhasorDefinition, Double, Double)
 

Creates a new <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected PhasorValueBase(
	<a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> parent,
	<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a> phasorDefinition,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> real,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> imaginary
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	parent As <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a>,
	phasorDefinition As <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>,
	real As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	imaginary As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
)
```

**C++**<br />
``` C++
protected:
PhasorValueBase(
	<a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a>^ parent, 
	<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>^ phasorDefinition, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> real, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> imaginary
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> * 
        phasorDefinition : <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a> * 
        real : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        imaginary : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> PhasorValueBase
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.PhasorValueBase = function(parent, phasorDefinition, real, imaginary);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IDataCell">GSF.PhasorProtocols.IDataCell</a><br />The <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> parent of this <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.</dd><dt>phasorDefinition</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IPhasorDefinition">GSF.PhasorProtocols.IPhasorDefinition</a><br />The <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a> associated with this <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.</dd><dt>real</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The real value of this <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.</dd><dt>imaginary</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The imaginary value of this <a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase Class</a><br /><a href="Overload_GSF_PhasorProtocols_PhasorValueBase__ctor">PhasorValueBase Overload</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />