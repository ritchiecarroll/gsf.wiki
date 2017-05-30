# IConfigurationLoader Interface
 

Represents the interface by which the time-series engine's system configuration is loaded from a configuration source.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Configuration">GSF.TimeSeries.Configuration</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IConfigurationLoader
```

**VB**<br />
``` VB
Public Interface IConfigurationLoader
```

**C++**<br />
``` C++
public interface class IConfigurationLoader
```

**F#**<br />
``` F#
type IConfigurationLoader =  interface end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Configuration.IConfigurationLoader = function();
GSF.TimeSeries.Configuration.IConfigurationLoader.createInterface('GSF.TimeSeries.Configuration.IConfigurationLoader');
```

The IConfigurationLoader type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Configuration_IConfigurationLoader_CanAugment">CanAugment</a></td><td>
Gets the flag that indicates whether augmentation is supported by this configuration loader.</td></tr></table>&nbsp;
<a href="#iconfigurationloader-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Configuration_IConfigurationLoader_Augment">Augment</a></td><td>
Augments the given configuration data set with the changes tracked since the version of the given configuration data set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Configuration_IConfigurationLoader_Load">Load</a></td><td>
Loads the entire configuration data set from scratch.</td></tr></table>&nbsp;
<a href="#iconfigurationloader-interface">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Configuration_IConfigurationLoader_ProcessException">ProcessException</a></td><td>
Occurs when the configuration loader encounters a non-catastrophic exception.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_TimeSeries_Configuration_IConfigurationLoader_StatusMessage">StatusMessage</a></td><td>
Occurs when the configuration loader has a message to provide about its current status.</td></tr></table>&nbsp;
<a href="#iconfigurationloader-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_TimeSeries_Configuration">GSF.TimeSeries.Configuration Namespace</a><br />