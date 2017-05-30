# UserAccount Class
 

Model for UserAccount table.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Security.Model.UserAccount<br />
**Namespace:**&nbsp;<a href="N_GSF_Security_Model">GSF.Security.Model</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="T_GSF_ComponentModel_DataAnnotations_PrimaryLabelAttribute">PrimaryLabelAttribute</a>("Name")]
public class UserAccount
```

**VB**<br />
``` VB
<<a href="T_GSF_ComponentModel_DataAnnotations_PrimaryLabelAttribute">PrimaryLabelAttribute</a>("Name")>
Public Class UserAccount
```

**C++**<br />
``` C++
[<a href="T_GSF_ComponentModel_DataAnnotations_PrimaryLabelAttribute">PrimaryLabelAttribute</a>(L"Name")]
public ref class UserAccount
```

**F#**<br />
``` F#
[<<a href="T_GSF_ComponentModel_DataAnnotations_PrimaryLabelAttribute">PrimaryLabelAttribute</a>("Name")>]
type UserAccount =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Security.Model.UserAccount = function();

Type.createClass(
	'GSF.Security.Model.UserAccount');
```

The UserAccount type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_Model_UserAccount__ctor">UserAccount</a></td><td>
Initializes a new instance of the UserAccount class</td></tr></table>&nbsp;
<a href="#useraccount-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_Model_UserAccount_ChangePasswordOn">ChangePasswordOn</a></td><td>
Change password on date field - for DB authentication only.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_Model_UserAccount_CreatedBy">CreatedBy</a></td><td>
Created by field.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_Model_UserAccount_CreatedOn">CreatedOn</a></td><td>
Created on field.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_Model_UserAccount_DefaultNodeID">DefaultNodeID</a></td><td>
Default Node ID field.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_Model_UserAccount_Email">Email</a></td><td>
E-mail field - for DB authentication only.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_Model_UserAccount_FirstName">FirstName</a></td><td>
First name field - for DB authentication only.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_Model_UserAccount_ID">ID</a></td><td>
Unique user account ID field.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_Model_UserAccount_LastName">LastName</a></td><td>
Last name field - for DB authentication only.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_Model_UserAccount_LockedOut">LockedOut</a></td><td>
User locked-out field.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_Model_UserAccount_Name">Name</a></td><td>
User name field - stores SID for AD authentication.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_Model_UserAccount_Password">Password</a></td><td>
Password field - stores password hash for DB authentication only.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_Model_UserAccount_Phone">Phone</a></td><td>
Phone number field - for DB authentication only.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_Model_UserAccount_UpdatedBy">UpdatedBy</a></td><td>
Updated by field.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_Model_UserAccount_UpdatedOn">UpdatedOn</a></td><td>
Updated on field.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_Model_UserAccount_UseADAuthentication">UseADAuthentication</a></td><td>
Use Active Directory authentication field.</td></tr></table>&nbsp;
<a href="#useraccount-class">Back to Top</a>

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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#useraccount-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#useraccount-class">Back to Top</a>

## Remarks
A record in this table can represent a database defined user with associated detail or an Active Directory user that maintains its own user details.

## See Also


#### Reference
<a href="N_GSF_Security_Model">GSF.Security.Model Namespace</a><br />