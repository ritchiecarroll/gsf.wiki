# RoutingTablesAdaptersList Fields
 

The <a href="T_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList">RoutingTablesAdaptersList</a> type exposes the following members.


## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList_ExistingAdapter">ExistingAdapter</a></td><td>
A list of all <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> that existed in the old route calculation, and also exist in the new route calculation.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList_NewAdapter">NewAdapter</a></td><td>
A list of all <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> that did NOT existed in the old route calculation, but do exist in the new route calculation.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList_NewAndExistingAdapters">NewAndExistingAdapters</a></td><td>
A union of <a href="F_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList_NewAdapter">NewAdapter</a> with <a href="F_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList_ExistingAdapter">ExistingAdapter</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList_OldAdapter">OldAdapter</a></td><td>
A list of all <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> that existed in the old route calculation, but do NOT exist in the new route calculation.</td></tr></table>&nbsp;
<a href="#routingtablesadapterslist-fields">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_RoutingTablesAdaptersList">RoutingTablesAdaptersList Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />