# DataCellBase Constructor (IDataFrame, IConfigurationCell, UInt16, Int32, Int32, Int32)
 

Creates a new <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected DataCellBase(
	<a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a> parent,
	<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> configurationCell,
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> statusFlags,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumPhasors,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumAnalogs,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumDigitals
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	parent As <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a>,
	configurationCell As <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>,
	statusFlags As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>,
	maximumPhasors As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	maximumAnalogs As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	maximumDigitals As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
protected:
DataCellBase(
	<a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a>^ parent, 
	<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>^ configurationCell, 
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> statusFlags, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumPhasors, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumAnalogs, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumDigitals
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a> * 
        configurationCell : <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> * 
        statusFlags : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> * 
        maximumPhasors : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        maximumAnalogs : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        maximumDigitals : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> DataCellBase
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.DataCellBase = function(parent, configurationCell, statusFlags, maximumPhasors, maximumAnalogs, maximumDigitals);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IDataFrame">GSF.PhasorProtocols.IDataFrame</a><br />The reference to parent <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a> of this <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>.</dd><dt>configurationCell</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IConfigurationCell">GSF.PhasorProtocols.IConfigurationCell</a><br />The <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> associated with this <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>.</dd><dt>statusFlags</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The default status flags to apply to this <a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase</a>.</dd><dt>maximumPhasors</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Sets the maximum number of phasors for the <a href="P_GSF_PhasorProtocols_DataCellBase_PhasorValues">PhasorValues</a> collection.</dd><dt>maximumAnalogs</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Sets the maximum number of phasors for the <a href="P_GSF_PhasorProtocols_DataCellBase_AnalogValues">AnalogValues</a> collection.</dd><dt>maximumDigitals</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Sets the maximum number of phasors for the <a href="P_GSF_PhasorProtocols_DataCellBase_DigitalValues">DigitalValues</a> collection.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_DataCellBase">DataCellBase Class</a><br /><a href="Overload_GSF_PhasorProtocols_DataCellBase__ctor">DataCellBase Overload</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />