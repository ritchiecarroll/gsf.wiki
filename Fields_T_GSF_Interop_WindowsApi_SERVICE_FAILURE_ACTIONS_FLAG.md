# SERVICE_FAILURE_ACTIONS_FLAG Fields
 

The <a href="T_GSF_Interop_WindowsApi_SERVICE_FAILURE_ACTIONS_FLAG">WindowsApi.SERVICE_FAILURE_ACTIONS_FLAG</a> type exposes the following members.


## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Interop_WindowsApi_SERVICE_FAILURE_ACTIONS_FLAG_bFailureAction">bFailureAction</a></td><td>
If this member is TRUE and the service has configured failure actions, the failure actions are queued if the service process terminates without reporting a status of SERVICE_STOPPED or if it enters the SERVICE_STOPPED state but the dwWin32ExitCode member of the SERVICE_STATUS structure is not ERROR_SUCCESS (0). If this member is FALSE and the service has configured failure actions, the failure actions are queued only if the service terminates without reporting a status of SERVICE_STOPPED.</td></tr></table>&nbsp;
<a href="#service_failure_actions_flag-fields">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Interop_WindowsApi_SERVICE_FAILURE_ACTIONS_FLAG">WindowsApi.SERVICE_FAILURE_ACTIONS_FLAG Structure</a><br /><a href="N_GSF_Interop">GSF.Interop Namespace</a><br />