# SecurityProviderUtility Methods
 

The <a href="T_GSF_Security_SecurityProviderUtility">SecurityProviderUtility</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_SecurityProviderUtility_CreateProvider">CreateProvider</a></td><td>
Creates a new <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a> based on the settings in the config file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_SecurityProviderUtility_EncryptPassword">EncryptPassword</a></td><td>
Encrypts the password to a one-way hash using the SHA1 hash algorithm.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_SecurityProviderUtility_GeneratePassword">GeneratePassword</a></td><td>
Generates a random password of the specified *length* with at least one uppercase letter, one lowercase letter, one special character and one digit.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_SecurityProviderUtility_IsRegexMatch">IsRegexMatch</a></td><td>
Determines if the specified *target* matches the specified *spec*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_SecurityProviderUtility_IsResourceAccessible">IsResourceAccessible</a></td><td>
Determines if the current user, as defined by the <a href="http://msdn2.microsoft.com/en-us/library/075dt2hk" target="_blank">CurrentPrincipal</a>, has permission to access the specified *resource* based on settings in the config file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_SecurityProviderUtility_IsResourceSecurable">IsResourceSecurable</a></td><td>
Determines if the specified *resource* is to be secured based on settings in the config file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_SecurityProviderUtility_SendNotification">SendNotification</a></td><td>
Sends email notification message to the specified *recipient* using settings specified in the config file.</td></tr></table>&nbsp;
<a href="#securityproviderutility-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Security_SecurityProviderUtility">SecurityProviderUtility Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />