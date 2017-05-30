# SERVICE_FAILURE_ACTIONS Fields
 

The <a href="T_GSF_Interop_WindowsApi_SERVICE_FAILURE_ACTIONS">WindowsApi.SERVICE_FAILURE_ACTIONS</a> type exposes the following members.


## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Interop_WindowsApi_SERVICE_FAILURE_ACTIONS_cActions">cActions</a></td><td>
The number of elements in the lpsaActions array.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Interop_WindowsApi_SERVICE_FAILURE_ACTIONS_dwResetPeriod">dwResetPeriod</a></td><td>
The time after which to reset the failure count to zero if there are no failures, in seconds. Specify INFINITE to indicate that this value should never be reset.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Interop_WindowsApi_SERVICE_FAILURE_ACTIONS_lpCommand">lpCommand</a></td><td>
The command line of the process for the CreateProcess function to execute in response to the SC_ACTION_RUN_COMMAND service controller action. This process runs under the same account as the service.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Interop_WindowsApi_SERVICE_FAILURE_ACTIONS_lpRebootMsg">lpRebootMsg</a></td><td>
The message to be broadcast to server users before rebooting in response to the SC_ACTION_REBOOT service controller action.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Interop_WindowsApi_SERVICE_FAILURE_ACTIONS_lpsaActions">lpsaActions</a></td><td>
A pointer to an array of SC_ACTION structures.</td></tr></table>&nbsp;
<a href="#service_failure_actions-fields">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Interop_WindowsApi_SERVICE_FAILURE_ACTIONS">WindowsApi.SERVICE_FAILURE_ACTIONS Structure</a><br /><a href="N_GSF_Interop">GSF.Interop Namespace</a><br />