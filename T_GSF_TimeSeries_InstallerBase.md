# InstallerBase Class
 

Defines a common installer class for the applications based on the time-series framework.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">System.ComponentModel.Component</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">System.Configuration.Install.Installer</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.TimeSeries.InstallerBase<br />
**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class InstallerBase : <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>
```

**VB**<br />
``` VB
Public Class InstallerBase
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>
```

**C++**<br />
``` C++
public ref class InstallerBase : public <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>
```

**F#**<br />
``` F#
type InstallerBase =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.InstallerBase = function();

Type.createClass(
	'GSF.TimeSeries.InstallerBase',
	<a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>);
```

The InstallerBase type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_InstallerBase__ctor">InstallerBase</a></td><td>
Initializes a new instance of the InstallerBase class</td></tr></table>&nbsp;
<a href="#installerbase-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/w2kf6w79" target="_blank">CanRaiseEvents</a></td><td>
Gets a value indicating whether the component can raise an event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_TimeSeries_InstallerBase_ConfigurationName">ConfigurationName</a></td><td>
Gets associated application configuration file name.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3c1xtx35" target="_blank">Container</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/z7xdfy67" target="_blank">IContainer</a> that contains the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/k1z73zd9" target="_blank">Context</a></td><td>
Gets or sets information about the current installation.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c58hb4bw" target="_blank">DesignMode</a></td><td>
Gets a value that indicates whether the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is currently in design mode.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xe4ht2sc" target="_blank">Events</a></td><td>
Gets the list of event handlers that are attached to this <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/yak5xd52" target="_blank">HelpText</a></td><td>
Gets the help text for all the installers in the installer collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2tsbx04t" target="_blank">Installers</a></td><td>
Gets the collection of installers that this installer contains.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2e25a43s" target="_blank">Parent</a></td><td>
Gets or sets the installer containing the collection that this installer belongs to.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1fycyexx" target="_blank">Site</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/bafktt51" target="_blank">ISite</a> of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr></table>&nbsp;
<a href="#installerbase-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/5e7k0366" target="_blank">Commit</a></td><td>
When overridden in a derived class, completes the install transaction.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a></td><td>
Releases all resources used by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/d9yzd5cx" target="_blank">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> and optionally releases the managed resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/az5741fh" target="_blank">Finalize</a></td><td>
Releases unmanaged resources and performs other cleanup operations before the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c6y7316f" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/6szz9afc" target="_blank">GetService</a></td><td>
Returns an object that represents a service provided by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> or by its <a href="http://msdn2.microsoft.com/en-us/library/bxa2xz9d" target="_blank">Container</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_InstallerBase_Install">Install</a></td><td>
Installs the class.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/6a9x53dx" target="_blank">Installer.Install(IDictionary)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ek4ac897" target="_blank">OnAfterInstall</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/es9s0t28" target="_blank">AfterInstall</a> event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1hbeh5e2" target="_blank">OnAfterRollback</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/5kas3h9y" target="_blank">AfterRollback</a> event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/70f686dc" target="_blank">OnAfterUninstall</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/cxy82afk" target="_blank">AfterUninstall</a> event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/abzs61ey" target="_blank">OnBeforeInstall</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/ehx9zsk5" target="_blank">BeforeInstall</a> event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/28eye9w3" target="_blank">OnBeforeRollback</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/fscfb1kd" target="_blank">BeforeRollback</a> event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/5t10sth6" target="_blank">OnBeforeUninstall</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/3s772hzx" target="_blank">BeforeUninstall</a> event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/fd5f15fd" target="_blank">OnCommitted</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/70xa70f6" target="_blank">Committed</a> event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/9ftxc6xb" target="_blank">OnCommitting</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/ekk26c1w" target="_blank">Committing</a> event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_InstallerBase_OnSystemSettingsLoaded">OnSystemSettingsLoaded</a></td><td>
Called when system settings are loaded.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xaa5h264" target="_blank">Rollback</a></td><td>
When overridden in a derived class, restores the pre-installation state of the computer.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/z819d1t5" target="_blank">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> containing the name of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>, if any. This method should not be overridden.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4th99k30" target="_blank">Uninstall</a></td><td>
When overridden in a derived class, removes an installation.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr></table>&nbsp;
<a href="#installerbase-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/es9s0t28" target="_blank">AfterInstall</a></td><td>
Occurs after the <a href="http://msdn2.microsoft.com/en-us/library/6a9x53dx" target="_blank">Install(IDictionary)</a> methods of all the installers in the <a href="http://msdn2.microsoft.com/en-us/library/2tsbx04t" target="_blank">Installers</a> property have run.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/5kas3h9y" target="_blank">AfterRollback</a></td><td>
Occurs after the installations of all the installers in the <a href="http://msdn2.microsoft.com/en-us/library/2tsbx04t" target="_blank">Installers</a> property are rolled back.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/cxy82afk" target="_blank">AfterUninstall</a></td><td>
Occurs after all the installers in the <a href="http://msdn2.microsoft.com/en-us/library/2tsbx04t" target="_blank">Installers</a> property perform their uninstallation operations.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ehx9zsk5" target="_blank">BeforeInstall</a></td><td>
Occurs before the <a href="http://msdn2.microsoft.com/en-us/library/6a9x53dx" target="_blank">Install(IDictionary)</a> method of each installer in the installer collection has run.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/fscfb1kd" target="_blank">BeforeRollback</a></td><td>
Occurs before the installers in the <a href="http://msdn2.microsoft.com/en-us/library/2tsbx04t" target="_blank">Installers</a> property are rolled back.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3s772hzx" target="_blank">BeforeUninstall</a></td><td>
Occurs before the installers in the <a href="http://msdn2.microsoft.com/en-us/library/2tsbx04t" target="_blank">Installers</a> property perform their uninstall operations.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/70xa70f6" target="_blank">Committed</a></td><td>
Occurs after all the installers in the <a href="http://msdn2.microsoft.com/en-us/library/2tsbx04t" target="_blank">Installers</a> property have committed their installations.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ekk26c1w" target="_blank">Committing</a></td><td>
Occurs before the installers in the <a href="http://msdn2.microsoft.com/en-us/library/2tsbx04t" target="_blank">Installers</a> property committ their installations.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/79e7ka7s" target="_blank">Installer</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/adz0f023" target="_blank">Disposed</a></td><td>
Occurs when the component is disposed by a call to the <a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a> method.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr></table>&nbsp;
<a href="#installerbase-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#installerbase-class">Back to Top</a>

## Remarks
Users may choose to only install service application or its management tools, in either case common installation steps need to occur, so these steps are managed in this one common base class.

## See Also


#### Reference
<a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />