# MetadataRecord.AlarmEmails Property 
 

Gets or sets a comma-separated list of email addresses that will receive alarm notification email messages based on the <a href="P_GSF_Historian_Files_MetadataRecord_AlarmFlags">AlarmFlags</a> settings for the <a href="P_GSF_Historian_Files_MetadataRecord_HistorianID">HistorianID</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> AlarmEmails { get; set; }
```

**VB**<br />
``` VB
Public Property AlarmEmails As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ AlarmEmails {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value);
}
```

**F#**<br />
``` F#
member AlarmEmails : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_AlarmEmails();
function set_AlarmEmails(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>The value being assigned is a null string.</td></tr></table>

## Remarks
Maximum length for AlarmEmails is 512 characters.

## See Also


#### Reference
<a href="T_GSF_Historian_Files_MetadataRecord">MetadataRecord Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />