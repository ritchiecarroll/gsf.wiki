# DataService.OnServiceHostCreated Method 
 

Raises the <a href="E_GSF_ServiceModel_SelfHostingService_ServiceHostCreated">ServiceHostCreated</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void OnServiceHostCreated()
```

**VB**<br />
``` VB
Protected Overrides Sub OnServiceHostCreated
```

**C++**<br />
``` C++
protected:
virtual void OnServiceHostCreated() override
```

**F#**<br />
``` F#
abstract OnServiceHostCreated : unit -> unit 
override OnServiceHostCreated : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnServiceHostCreated();
```


## Remarks
We override default behavior to update the default close timeout and to make sure the maximum number of items are allowed in the returned graph.

## See Also


#### Reference
<a href="T_GSF_Historian_DataServices_DataService">DataService Class</a><br /><a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices Namespace</a><br />