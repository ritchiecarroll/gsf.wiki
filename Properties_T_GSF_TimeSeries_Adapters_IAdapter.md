# IAdapter Properties
 

The <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_AutoStart">AutoStart</a></td><td>
Gets or sets flag indicating if adapter should automatically start or connect on demand.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_ConnectionInfo">ConnectionInfo</a></td><td>
Gets connection info for adapter, if any.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_ConnectionString">ConnectionString</a></td><td>
Gets or sets key/value pair connection information specific to <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_DataSource">DataSource</a></td><td>
Gets or sets <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> based data source available to <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ISupportLifecycle_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the object is enabled.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_ID">ID</a></td><td>
Gets or sets the numeric ID associated with this <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_InitializationTimeout">InitializationTimeout</a></td><td>
Gets or sets maximum time system will wait during <a href="M_GSF_TimeSeries_Adapters_IAdapter_Start">Start()</a> for initialization.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_Initialized">Initialized</a></td><td>
Gets or sets flag indicating if the adapter has been initialized successfully.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_InputMeasurementKeys">InputMeasurementKeys</a></td><td>
Gets or sets primary keys of input measurements the adapter expects.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ISupportLifecycle_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_Name">Name</a></td><td>
Gets or sets name of this <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_OutputMeasurements">OutputMeasurements</a></td><td>
Gets or sets output measurements that the adapter will produce, if any.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_ProcessedMeasurements">ProcessedMeasurements</a></td><td>
Gets the total number of measurements processed thus far by the <a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_ProcessingInterval">ProcessingInterval</a></td><td>
Gets or sets the desired processing interval, in milliseconds, for the adapter.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_Settings">Settings</a></td><td>
Gets settings <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> parsed when <a href="P_GSF_TimeSeries_Adapters_IAdapter_ConnectionString">ConnectionString</a> was assigned.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_StartTimeConstraint">StartTimeConstraint</a></td><td>
Gets the start time temporal processing constraint defined by call to <a href="M_GSF_TimeSeries_Adapters_IAdapter_SetTemporalConstraint">SetTemporalConstraint(String, String, String)</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IProvideStatus_Status">Status</a></td><td>
Gets the current status details about object providing status information.
 (Inherited from <a href="T_GSF_IProvideStatus">IProvideStatus</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_StopTimeConstraint">StopTimeConstraint</a></td><td>
Gets the stop time temporal processing constraint defined by call to <a href="M_GSF_TimeSeries_Adapters_IAdapter_SetTemporalConstraint">SetTemporalConstraint(String, String, String)</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Adapters_IAdapter_SupportsTemporalProcessing">SupportsTemporalProcessing</a></td><td>
Gets the flag indicating if this adapter supports temporal processing.</td></tr></table>&nbsp;
<a href="#iadapter-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter Interface</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />