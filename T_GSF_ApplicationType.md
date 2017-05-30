# ApplicationType Enumeration
 

Specifies the type of the application.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum ApplicationType
```

**VB**<br />
``` VB
Public Enumeration ApplicationType
```

**C++**<br />
``` C++
public enum class ApplicationType
```

**F#**<br />
``` F#
type ApplicationType
```

**JavaScript**<br />
``` JavaScript
GSF.ApplicationType = function();
GSF.ApplicationType.createEnum('GSF.ApplicationType', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.ApplicationType.Unknown">**Unknown**</td><td>0</td><td>Application is of unknown type.</td></tr><tr><td /><td target="F:GSF.ApplicationType.Native">**Native**</td><td>1</td><td>Application doesn't require a subsystem.</td></tr><tr><td /><td target="F:GSF.ApplicationType.WindowsGui">**WindowsGui**</td><td>2</td><td>Application runs in the Windows GUI subsystem.</td></tr><tr><td /><td target="F:GSF.ApplicationType.WindowsCui">**WindowsCui**</td><td>3</td><td>Application runs in the Windows character subsystem.</td></tr><tr><td /><td target="F:GSF.ApplicationType.OS2Cui">**OS2Cui**</td><td>5</td><td>Application runs in the OS/2 character subsystem.</td></tr><tr><td /><td target="F:GSF.ApplicationType.PosixCui">**PosixCui**</td><td>7</td><td>Application runs in the POSIX character subsystem.</td></tr><tr><td /><td target="F:GSF.ApplicationType.NativeWindows">**NativeWindows**</td><td>8</td><td>Application is a native Win9x driver.</td></tr><tr><td /><td target="F:GSF.ApplicationType.WindowsCEGui">**WindowsCEGui**</td><td>9</td><td>Application runs in the Windows CE subsystem.</td></tr><tr><td /><td target="F:GSF.ApplicationType.Web">**Web**</td><td>100</td><td>The application is a web site or web application.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />