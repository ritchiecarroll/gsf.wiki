# DigitalValueBase Constructor (IDataCell, IDigitalDefinition, UInt16)
 

Creates a new <a href="T_GSF_PhasorProtocols_DigitalValueBase">DigitalValueBase</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected DigitalValueBase(
	<a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> parent,
	<a href="T_GSF_PhasorProtocols_IDigitalDefinition">IDigitalDefinition</a> digitalDefinition,
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> value
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	parent As <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a>,
	digitalDefinition As <a href="T_GSF_PhasorProtocols_IDigitalDefinition">IDigitalDefinition</a>,
	value As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>
)
```

**C++**<br />
``` C++
protected:
DigitalValueBase(
	<a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a>^ parent, 
	<a href="T_GSF_PhasorProtocols_IDigitalDefinition">IDigitalDefinition</a>^ digitalDefinition, 
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> value
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> * 
        digitalDefinition : <a href="T_GSF_PhasorProtocols_IDigitalDefinition">IDigitalDefinition</a> * 
        value : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> -> DigitalValueBase
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.DigitalValueBase = function(parent, digitalDefinition, value);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IDataCell">GSF.PhasorProtocols.IDataCell</a><br />The <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> parent of this <a href="T_GSF_PhasorProtocols_DigitalValueBase">DigitalValueBase</a>.</dd><dt>digitalDefinition</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IDigitalDefinition">GSF.PhasorProtocols.IDigitalDefinition</a><br />The <a href="T_GSF_PhasorProtocols_IDigitalDefinition">IDigitalDefinition</a> associated with this <a href="T_GSF_PhasorProtocols_DigitalValueBase">DigitalValueBase</a>.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The unsigned 16-bit integer value (composed of digital bits) that represents this <a href="T_GSF_PhasorProtocols_DigitalValueBase">DigitalValueBase</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_DigitalValueBase">DigitalValueBase Class</a><br /><a href="Overload_GSF_PhasorProtocols_DigitalValueBase__ctor">DigitalValueBase Overload</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />