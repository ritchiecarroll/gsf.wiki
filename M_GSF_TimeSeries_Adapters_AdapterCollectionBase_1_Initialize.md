# AdapterCollectionBase(*T*).Initialize Method 
 

Loads all <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> implementations defined in <a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_DataSource">DataSource</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void Initialize()
```

**VB**<br />
``` VB
Public Overridable Sub Initialize
```

**C++**<br />
``` C++
public:
virtual void Initialize()
```

**F#**<br />
``` F#
abstract Initialize : unit -> unit 
override Initialize : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function Initialize();
```


#### Implements
<a href="M_GSF_ISupportLifecycle_Initialize">ISupportLifecycle.Initialize()</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8w0s4024" target="_blank">NullReferenceException</a></td><td>DataSource is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>DataMember is null or empty.</td></tr></table>

## Remarks

Table name specified in <a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_DataMember">DataMember</a> from <a href="P_GSF_TimeSeries_Adapters_AdapterCollectionBase_1_DataSource">DataSource</a> is expected to have the following table column names:<br /> ID, AdapterName, AssemblyName, TypeName, ConnectionString<br /> ID column type should be integer based, all other column types are expected to be string based.

Note that when calling this method any existing items will be cleared allowing a "re-initialize".


## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">AdapterCollectionBase(T) Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />