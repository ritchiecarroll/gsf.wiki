# AdoSecurityProvider.DefaultPasswordRequirementsRegex Field
 

Default regular expression used to validate new database user passwords.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public const <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> DefaultPasswordRequirementsRegex = "^.*(?=.{8,})(?=.*\d)(?=.*[a-z])(?=.*[A-Z]).*$"
```

**VB**<br />
``` VB
Public Const DefaultPasswordRequirementsRegex As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = "^.*(?=.{8,})(?=.*\d)(?=.*[a-z])(?=.*[A-Z]).*$"
```

**C++**<br />
``` C++
public:
literal <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ DefaultPasswordRequirementsRegex = "^.*(?=.{8,})(?=.*\d)(?=.*[a-z])(?=.*[A-Z]).*$"
```

**F#**<br />
``` F#
static val mutable DefaultPasswordRequirementsRegex: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>
```

**JavaScript**<br />
``` JavaScript
var GSF.Security.AdoSecurityProvider.DefaultPasswordRequirementsRegex
```


#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## See Also


#### Reference
<a href="T_GSF_Security_AdoSecurityProvider">AdoSecurityProvider Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />