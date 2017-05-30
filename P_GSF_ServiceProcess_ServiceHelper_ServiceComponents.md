# ServiceHelper.ServiceComponents Property 
 

Gets a list of components that implement the <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a> interface used by the <a href="P_GSF_ServiceProcess_ServiceHelper_ParentService">ParentService</a>.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)]
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Advanced)]
public <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> ServiceComponents { get; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>
<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Advanced)>
Public ReadOnly Property ServiceComponents As <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)
	Get
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)]
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>::Advanced)]
property <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ ServiceComponents {
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ get ();
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/6bffwzcf" target="_blank">BrowsableAttribute</a>(false)>]
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Advanced)>]
member ServiceComponents : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> with get

```

**JavaScript**<br />
``` JavaScript
function get_ServiceComponents();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />