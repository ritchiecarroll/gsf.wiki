# ReportingProcessCollection.InsertItem Method 
 

Inserts an element into the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a> at the specified index.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Reports">GSF.TimeSeries.Reports</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void InsertItem(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index,
	<a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess</a> item
)
```

**VB**<br />
``` VB
Protected Overrides Sub InsertItem ( 
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	item As <a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess</a>
)
```

**C++**<br />
``` C++
protected:
virtual void InsertItem(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index, 
	<a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess</a>^ item
) override
```

**F#**<br />
``` F#
abstract InsertItem : 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        item : <a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess</a> -> unit 
override InsertItem : 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        item : <a href="T_GSF_TimeSeries_Reports_IReportingProcess">IReportingProcess</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function InsertItem(index, item);
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based index at which *item* should be inserted.</dd><dt>item</dt><dd>Type: <a href="T_GSF_TimeSeries_Reports_IReportingProcess">GSF.TimeSeries.Reports.IReportingProcess</a><br />The object to insert. The value can be null for reference types.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*index* is less than zero. -or- *index* is greater than <a href="http://msdn2.microsoft.com/en-us/library/ms132433" target="_blank">Count</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Reports_ReportingProcessCollection">ReportingProcessCollection Class</a><br /><a href="N_GSF_TimeSeries_Reports">GSF.TimeSeries.Reports Namespace</a><br />