# ConfigurationCellBase Constructor (IConfigurationFrame, UInt16, Int32, Int32, Int32)
 

Creates a new <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected ConfigurationCellBase(
	<a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> parent,
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> idCode,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumPhasors,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumAnalogs,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumDigitals
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	parent As <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>,
	idCode As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>,
	maximumPhasors As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	maximumAnalogs As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	maximumDigitals As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
protected:
ConfigurationCellBase(
	<a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>^ parent, 
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> idCode, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumPhasors, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumAnalogs, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumDigitals
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> * 
        idCode : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> * 
        maximumPhasors : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        maximumAnalogs : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        maximumDigitals : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> ConfigurationCellBase
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.ConfigurationCellBase = function(parent, idCode, maximumPhasors, maximumAnalogs, maximumDigitals);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IConfigurationFrame">GSF.PhasorProtocols.IConfigurationFrame</a><br />The reference to parent <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> of this <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.</dd><dt>idCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The numeric ID code for this <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.</dd><dt>maximumPhasors</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Sets the maximum number of phasors for the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_PhasorDefinitions">PhasorDefinitions</a> collection.</dd><dt>maximumAnalogs</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Sets the maximum number of phasors for the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_AnalogDefinitions">AnalogDefinitions</a> collection.</dd><dt>maximumDigitals</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Sets the maximum number of phasors for the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_DigitalDefinitions">DigitalDefinitions</a> collection.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase Class</a><br /><a href="Overload_GSF_PhasorProtocols_ConfigurationCellBase__ctor">ConfigurationCellBase Overload</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />