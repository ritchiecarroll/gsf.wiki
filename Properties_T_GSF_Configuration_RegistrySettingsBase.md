# RegistrySettingsBase Properties
 

The <a href="T_GSF_Configuration_RegistrySettingsBase">RegistrySettingsBase</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_SettingsBase_Culture">Culture</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/kx54z3k7" target="_blank">CultureInfo</a> to use for the conversion of setting values to and from <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_SettingsBase_Item">Item</a></td><td>
Gets or sets the value of the specified field or property.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_RegistrySettingsBase_KeyName">KeyName</a></td><td>
Gets or sets name of default key used to access settings in the registry (e.g., "General Settings").</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Configuration_SettingsBase_MemberAccessBindingFlags">MemberAccessBindingFlags</a></td><td>
Gets or sets <a href="http://msdn2.microsoft.com/en-us/library/cexkb29a" target="_blank">BindingFlags</a> used to access fields and properties of derived class.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_SettingsBase_RequireSerializeSettingAttribute">RequireSerializeSettingAttribute</a></td><td>
Gets or sets flag that determines if <a href="T_GSF_Configuration_SerializeSettingAttribute">SerializeSettingAttribute</a> is required to exist before a field or property is serialized to the configuration file; defaults to False.
 (Inherited from <a href="T_GSF_Configuration_SettingsBase">SettingsBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_RegistrySettingsBase_RootPath">RootPath</a></td><td>
Gets or sets root registry path used to access settings in the registry (e.g., "HKEY_CURRENT_USER\\Software\\My Company\\My Product\\").</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_RegistrySettingsBase_UseCategoryAttributes">UseCategoryAttributes</a></td><td>
Gets or sets value that determines whether a <a href="http://msdn2.microsoft.com/en-us/library/w0ee2hf1" target="_blank">CategoryAttribute</a> applied to a field or property will be used for the registry key names.</td></tr></table>&nbsp;
<a href="#registrysettingsbase-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Configuration_RegistrySettingsBase">RegistrySettingsBase Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />