# ReportingProcessCollection.SetItem Method 
 

Replaces the element at the specified index.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Reports">GSF.TimeSeries.Reports</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void SetItem(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index,
	<a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess</a> item
)
```

**VB**<br />
``` VB
Protected Overrides Sub SetItem ( 
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	item As <a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess</a>
)
```

**C++**<br />
``` C++
protected:
virtual void SetItem(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index, 
	<a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess</a>^ item
) override
```

**F#**<br />
``` F#
abstract SetItem : 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        item : <a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess</a> -> unit 
override SetItem : 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        item : <a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function SetItem(index, item);
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based index of the element to replace.</dd><dt>item</dt><dd>Type: <a href="T_GSF_TimeSeries_Reports_IReportingProcess">GSF.TimeSeries.Reports.IReportingProcess</a><br />The new value for the element at the specified index. The value can be null for reference types.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*index* is less than zero. -or- *index* is greater than <a href="http://msdn2.microsoft.com/en-us/library/ms132433" target="_blank">Count</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Reports_ReportingProcessCollection">ReportingProcessCollection Class</a><br /><a href="N_GSF_TimeSeries_Reports">GSF.TimeSeries.Reports Namespace</a><br />