# ServiceInstallerEx Properties
 

The <a href="T_GSF_ServiceProcess_ServiceInstallerEx">ServiceInstallerEx</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/w2kf6w79" target="_blank">CanRaiseEvents</a></td><td>
Gets a value indicating whether the component can raise an event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3c1xtx35" target="_blank">Container</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/z7xdfy67" target="_blank">IContainer</a> that contains the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/k1z73zd9" target="_blank">Context</a></td><td>
Gets or sets information about the current installation.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dd989212" target="_blank">DelayedAutoStart</a></td><td>
Gets or sets a value that indicates whether the service should be delayed from starting until other automatically started services are running.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/709ffcsd" target="_blank">ServiceInstaller</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/63ckwyz1" target="_blank">Description</a></td><td>
Gets or sets the description for the service.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/709ffcsd" target="_blank">ServiceInstaller</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c58hb4bw" target="_blank">DesignMode</a></td><td>
Gets a value that indicates whether the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is currently in design mode.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dzzck13z" target="_blank">DisplayName</a></td><td>
Indicates the friendly name that identifies the service to the user.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/709ffcsd" target="_blank">ServiceInstaller</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xe4ht2sc" target="_blank">Events</a></td><td>
Gets the list of event handlers that are attached to this <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceInstallerEx_ExecuteActionsOnNonCrashErrors">ExecuteActionsOnNonCrashErrors</a></td><td>
Sets flag that determines when failure actions are to be executed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceInstallerEx_FailRebootMessage">FailRebootMessage</a></td><td>
Sets the service fail reboot message.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceInstallerEx_FailResetPeriod">FailResetPeriod</a></td><td>
Sets the time after which to reset the failure count to zero if there are no failures, in seconds. Specify <a href="http://msdn2.microsoft.com/en-us/library/65fh19xy" target="_blank">Infinite</a> to indicate that this value should never be reset.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceInstallerEx_FailRunCommand">FailRunCommand</a></td><td>
Sets the service fail run command.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/yak5xd52" target="_blank">HelpText</a></td><td>
Gets the help text for all the installers in the installer collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2tsbx04t" target="_blank">Installers</a></td><td>
Gets the collection of installers that this installer contains.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2e25a43s" target="_blank">Parent</a></td><td>
Gets or sets the installer containing the collection that this installer belongs to.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zab1y47x" target="_blank">ServiceName</a></td><td>
Indicates the name used by the system to identify this service. This property must be identical to the <a href="http://msdn2.microsoft.com/en-us/library/z8sxfb5y" target="_blank">ServiceName</a> of the service you want to install.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/709ffcsd" target="_blank">ServiceInstaller</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/8y0cxs05" target="_blank">ServicesDependedOn</a></td><td>
Indicates the services that must be running for this service to run.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/709ffcsd" target="_blank">ServiceInstaller</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1fycyexx" target="_blank">Site</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/bafktt51" target="_blank">ISite</a> of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceInstallerEx_StartOnInstall">StartOnInstall</a></td><td>
Sets the boolean value to configure the service to start after it is installed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceInstallerEx_StartTimeout">StartTimeout</a></td><td>
Sets the service start timeout in milliseconds.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ksek4ab8" target="_blank">StartType</a></td><td>
Indicates how and when this service is started.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/709ffcsd" target="_blank">ServiceInstaller</a>.)</td></tr></table>&nbsp;
<a href="#serviceinstallerex-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceInstallerEx">ServiceInstallerEx Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />