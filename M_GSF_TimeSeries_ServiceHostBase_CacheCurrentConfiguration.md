# ServiceHostBase.CacheCurrentConfiguration Method 
 

Caches the current system configuration.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void CacheCurrentConfiguration(
	<a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> configuration
)
```

**VB**<br />
``` VB
Protected Overridable Sub CacheCurrentConfiguration ( 
	configuration As <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>
)
```

**C++**<br />
``` C++
protected:
virtual void CacheCurrentConfiguration(
	<a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>^ configuration
)
```

**F#**<br />
``` F#
abstract CacheCurrentConfiguration : 
        configuration : <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> -> unit 
override CacheCurrentConfiguration : 
        configuration : <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function CacheCurrentConfiguration(configuration);
```


#### Parameters
&nbsp;<dl><dt>configuration</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">System.Data.DataSet</a><br />Configuration <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>.</dd></dl>

## Remarks
This method allows caching of the current system configuration so it can be used if primary configuration source is unavailable.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_ServiceHostBase">ServiceHostBase Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />