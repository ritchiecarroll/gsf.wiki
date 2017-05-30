# DataContext.ConfigureView(*TModel*, *THub*) Method (HttpRequestMessage, Object)
 

Configures a view establishing user roles based on modeled table *TModel* and SignalR *THub*.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void ConfigureView<TModel, THub>(
	<a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a> request,
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> viewBag
)
where TModel : class, new()
where THub : new(), <a href="T_GSF_Web_Hubs_IRecordOperationsHub">IRecordOperationsHub</a>

```

**VB**<br />
``` VB
Public Sub ConfigureView(Of TModel As {Class, New}, THub As {New, <a href="T_GSF_Web_Hubs_IRecordOperationsHub">IRecordOperationsHub</a>}) ( 
	request As <a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a>,
	viewBag As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
)
```

**C++**<br />
``` C++
public:
generic<typename TModel, typename THub>
where TModel : ref class, gcnew()
where THub : gcnew(), <a href="T_GSF_Web_Hubs_IRecordOperationsHub">IRecordOperationsHub</a>
void ConfigureView(
	<a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a>^ request, 
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ viewBag
)
```

**F#**<br />
``` F#
member ConfigureView : 
        request : <a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a> * 
        viewBag : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> unit  when 'TModel : not struct, new() when 'THub : new() and <a href="T_GSF_Web_Hubs_IRecordOperationsHub">IRecordOperationsHub</a>

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>request</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">System.Net.Http.HttpRequestMessage</a><br />HTTP request message for view used to derive route ID, if any.</dd><dt>viewBag</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Current view bag.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TModel</dt><dd>Modeled database table (or view).</dd><dt>THub</dt><dd>SignalR hub that implements <a href="T_GSF_Web_Hubs_IRecordOperationsHub">IRecordOperationsHub</a>.</dd></dl>

## Remarks
This is normally called from controller before returning view action result. For self-hosted web servers, route ID is passed as a command line parameter, e.g.: myview.cshtml?RouteID=ShowDeleted

## See Also


#### Reference
<a href="T_GSF_Web_Model_DataContext">DataContext Class</a><br /><a href="Overload_GSF_Web_Model_DataContext_ConfigureView">ConfigureView Overload</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />