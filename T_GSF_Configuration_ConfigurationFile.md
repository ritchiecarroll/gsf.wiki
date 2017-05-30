# ConfigurationFile Class
 

Represents a configuration file of a Windows or Web application.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Configuration.ConfigurationFile<br />
**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ConfigurationFile
```

**VB**<br />
``` VB
Public Class ConfigurationFile
```

**C++**<br />
``` C++
public ref class ConfigurationFile
```

**F#**<br />
``` F#
type ConfigurationFile =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Configuration.ConfigurationFile = function();

Type.createClass(
	'GSF.Configuration.ConfigurationFile');
```

The ConfigurationFile type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_ConfigurationFile_Configuration">Configuration</a></td><td>
Get the underlying <a href="http://msdn2.microsoft.com/en-us/library/s7kc101z" target="_blank">Configuration</a> that can be accessed using this ConfigurationFile object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_ConfigurationFile_Culture">Culture</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">CultureInfo</a> to use for the conversion of setting values to and from <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Configuration_ConfigurationFile_Current">Current</a></td><td>
Gets the ConfigurationFile object that represents the config file of the currently executing Windows or Web application.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_ConfigurationFile_Settings">Settings</a></td><td>
Gets the <a href="T_GSF_Configuration_CategorizedSettingsSection">CategorizedSettingsSection</a> object representing settings under the "categorizedSettings" section of the config file.</td></tr></table>&nbsp;
<a href="#configurationfile-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Configuration_ConfigurationFile_Open">Open</a></td><td>
Opens application config file at the specified *configFilePath*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_ConfigurationFile_Reload">Reload</a></td><td>
Reloads the current configuration settings from the configuration file that the ConfigurationFile represents.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_ConfigurationFile_RestoreDefaultUserSettings">RestoreDefaultUserSettings</a></td><td>
Restores all the default settings for <a href="T_GSF_Configuration_SettingScope">User</a> scoped settings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_ConfigurationFile_Save">Save()</a></td><td>
Writes the configuration settings contained within this ConfigurationFile object to the configuration file that it represents.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_ConfigurationFile_Save_1">Save(ConfigurationSaveMode)</a></td><td>
Writes the configuration settings contained within this ConfigurationFile object to the configuration file that it represents.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_ConfigurationFile_SaveAs">SaveAs</a></td><td>
Writes the configuration settings contained within this ConfigurationFile object to the specified configuration file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_ConfigurationFile_SetCryptoKey">SetCryptoKey</a></td><td>
Sets the key to be used for encrypting and decrypting values of <a href="P_GSF_Configuration_ConfigurationFile_Settings">Settings</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#configurationfile-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#configurationfile-class">Back to Top</a>

## Examples
This example shows how to save and read settings from the config file: 
```
using System;
using System.Configuration;
using GSF;
using GSF.Configuration;

class Program
{
    static void Main(string[] args)
    {
        // Get the application config file.
        ConfigurationFile config = ConfigurationFile.Current;

        // Get the sections of config file.
        CategorizedSettingsElementCollection startup = config.Settings["Startup"];
        CategorizedSettingsElementCollection passwords = config.Settings["Passwords"];
        CategorizedSettingsElementCollection monitoring = config.Settings["Monitoring"];
        KeyValueConfigurationCollection appSettings = config.Configuration.AppSettings.Settings;
        ConnectionStringSettingsCollection connStrings = config.Configuration.ConnectionStrings.ConnectionStrings;

        // Add settings to the config file under the "appSettings" section.
        appSettings.Add("SaveSettingOnExit", true.ToString());
        // Add settings to the config file under the "connectionStrings" section.
        connStrings.Add(new ConnectionStringSettings("DevSql", "Server=SqlServer;Database=Sandbox;Trusted_Connection=True"));
        // Add settings to the config (if they don't exist) under a custom "monitoring" section.
        monitoring.Add("RefreshInterval", 5, "Interval in seconds at which the Monitor screen is to be refreshed.");
        monitoring.Add("MessagesSnapshot", 30000, "Maximum messages length to be displayed on the Monitor screen.");
        // Add password to the config file encrypted (if it doesn't exist) under a custom "passwords" section.
        passwords.Add("Admin", "Adm1nP4ss", "Password used for performing administrative tasks.", true);
        // Add user-scope setting to the config (if it doesn't exist) under a custom "startup" section.
        startup.Add("Theme", "Default", "Application theme to use for the session.", false, SettingScope.User);
        config.Save();  // Save settings to the config file.

        // Read saved settings from the config file.
        bool saveSettingsOnExit = appSettings["SaveSettingOnExit"].Value.ParseBoolean();
        string devConnectionString = connStrings["DevSql"].ConnectionString;
        string appTheme = startup["Theme"].Value;
        string adminPassword = passwords["Admin"].Value;
        int refreshInterval = monitoring["RefreshInterval"].ValueAsInt32();
        int messagesSnapshot = monitoring["MessagesSnapshot"].ValueAsInt32();

        // Print the retrieved settings to the console.
        Console.WriteLine("SaveSettingOnExit = {0}", saveSettingsOnExit);
        Console.WriteLine("DevSql = {0}", devConnectionString);
        Console.WriteLine("Theme = {0}", appTheme);
        Console.WriteLine("Admin = {0}", adminPassword);
        Console.WriteLine("RefreshInterval = {0}", refreshInterval);
        Console.WriteLine("MessagesSnapshot = {0}", messagesSnapshot);

        Console.ReadLine();
    }
}
```
 This example shows the content of the config file from the sample code above: 
```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <configSections>
    <section name="categorizedSettings" type="GSF.Configuration.CategorizedSettingsSection, GSF.Core" />
  </configSections>
  <appSettings>
    <add key="SaveSettingOnExit" value="True" />
  </appSettings>
  <categorizedSettings>
    <startup>
      <add name="Theme" value="Default" description="Application theme to use for the session."
        encrypted="false" scope="User" />
    </startup>
    <passwords>
      <add name="Admin" value="C+0j6fE/N0Q9b5xaeDKgvRmSeY9zJkO1EQCr7cHoG3x24tztlbBB54PfWsuMGXc/"
        description="Password used for performing administrative tasks."
        encrypted="true" />
    </passwords>
    <monitoring>
      <add name="RefreshInterval" value="5" description="Interval in seconds at which the Monitor screen is to be refreshed."
        encrypted="false" />
      <add name="MessagesSnapshot" value="30000" description="Maximum messages length to be displayed on the Monitor screen."
        encrypted="false" />
    </monitoring>
  </categorizedSettings>
  <connectionStrings>
    <add name="DevSql" connectionString="Server=SqlServer;Database=Sandbox;Trusted_Connection=True" />
  </connectionStrings>
</configuration>
```


## See Also


#### Reference
<a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br /><a href="T_GSF_Configuration_CategorizedSettingsSection">GSF.Configuration.CategorizedSettingsSection</a><br /><a href="T_GSF_Configuration_CategorizedSettingsElement">GSF.Configuration.CategorizedSettingsElement</a><br /><a href="T_GSF_Configuration_CategorizedSettingsElementCollection">GSF.Configuration.CategorizedSettingsElementCollection</a><br />