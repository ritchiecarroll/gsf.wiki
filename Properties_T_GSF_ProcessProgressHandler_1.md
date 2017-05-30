# ProcessProgressHandler(*TUnit*) Properties
 

The <a href="T_GSF_ProcessProgressHandler_1">ProcessProgressHandler(TUnit)</a> generic type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ProcessProgressHandler_1_Complete">Complete</a></td><td>
Gets or sets current process progress (i.e., number of units completed processing so far) - note that when this property value is assigned, the callback function is automatically called with updated <a href="T_GSF_ProcessProgress_1">ProcessProgress(TUnit)</a> instance so consumer can track progress.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ProcessProgressHandler_1_ProcessProgress">ProcessProgress</a></td><td>
Gets instance of <a href="T_GSF_ProcessProgress_1">ProcessProgress(TUnit)</a> used to track progress for this handler.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ProcessProgressHandler_1_ProgressHandler">ProgressHandler</a></td><td>
Gets or sets reference to delegate handler used as a callback to report process progress.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ProcessProgressHandler_1_Total">Total</a></td><td>
Gets or sets total number of units to be processed.</td></tr></table>&nbsp;
<a href="#processprogresshandler(*tunit*)-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_ProcessProgressHandler_1">ProcessProgressHandler(TUnit) Class</a><br /><a href="N_GSF">GSF Namespace</a><br />