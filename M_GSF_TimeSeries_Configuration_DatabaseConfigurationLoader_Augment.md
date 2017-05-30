# DatabaseConfigurationLoader.Augment Method 
 

Augments the given configuration data set with the changes tracked since the version of the given configuration data set.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Configuration">GSF.TimeSeries.Configuration</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override void Augment(
	<a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> configuration
)
```

**VB**<br />
``` VB
Public Overrides Sub Augment ( 
	configuration As <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>
)
```

**C++**<br />
``` C++
public:
virtual void Augment(
	<a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>^ configuration
) override
```

**F#**<br />
``` F#
abstract Augment : 
        configuration : <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> -> unit 
override Augment : 
        configuration : <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function Augment(configuration);
```


#### Parameters
&nbsp;<dl><dt>configuration</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">System.Data.DataSet</a><br />The configuration data set to be augmented.</dd></dl>

#### Implements
<a href="M_GSF_TimeSeries_Configuration_IConfigurationLoader_Augment">IConfigurationLoader.Augment(DataSet)</a><br />

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Configuration_DatabaseConfigurationLoader">DatabaseConfigurationLoader Class</a><br /><a href="N_GSF_TimeSeries_Configuration">GSF.TimeSeries.Configuration Namespace</a><br />