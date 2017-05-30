# DataContext.EstablishUserRolesForPage(*TModel*, *THub*) Method (Object)
 

Looks up proper user roles for paged based on modeled security in <a href="T_GSF_Web_Hubs_RecordOperationsCache">RecordOperationsCache</a>.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void EstablishUserRolesForPage<TModel, THub>(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> viewBag
)
where TModel : class, new()
where THub : new(), <a href="T_GSF_Web_Hubs_IRecordOperationsHub">IRecordOperationsHub</a>

```

**VB**<br />
``` VB
Public Sub EstablishUserRolesForPage(Of TModel As {Class, New}, THub As {New, <a href="T_GSF_Web_Hubs_IRecordOperationsHub">IRecordOperationsHub</a>}) ( 
	viewBag As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
)
```

**C++**<br />
``` C++
public:
generic<typename TModel, typename THub>
where TModel : ref class, gcnew()
where THub : gcnew(), <a href="T_GSF_Web_Hubs_IRecordOperationsHub">IRecordOperationsHub</a>
void EstablishUserRolesForPage(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ viewBag
)
```

**F#**<br />
``` F#
member EstablishUserRolesForPage : 
        viewBag : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> unit  when 'TModel : not struct, new() when 'THub : new() and <a href="T_GSF_Web_Hubs_IRecordOperationsHub">IRecordOperationsHub</a>

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>viewBag</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />ViewBag for the current view.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TModel</dt><dd>Modeled database table (or view).</dd><dt>THub</dt><dd>SignalR hub that implements <a href="T_GSF_Web_Hubs_IRecordOperationsHub">IRecordOperationsHub</a>.</dd></dl>

## Remarks
Typically used in paged view model scenarios and invoked by controller prior to view rendering. Security is controlled at hub level, so failure to call will not impact security but may result in screen enabling and/or showing controls that the user does not actually have access to and upon attempted use will result in a security error.

## See Also


#### Reference
<a href="T_GSF_Web_Model_DataContext">DataContext Class</a><br /><a href="Overload_GSF_Web_Model_DataContext_EstablishUserRolesForPage">EstablishUserRolesForPage Overload</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />