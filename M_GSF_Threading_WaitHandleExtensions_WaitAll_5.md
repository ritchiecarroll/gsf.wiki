# WaitHandleExtensions.WaitAll Method (IEnumerable(ManualResetEventSlim), TimeSpan, CancellationToken)
 

Waits for all the specified <a href="http://msdn2.microsoft.com/en-us/library/dd270790" target="_blank">ManualResetEventSlim</a> elements to receive a signal, using a <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> value to specify the maximum time interval to wait.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> WaitAll(
	this <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/dd270790" target="_blank">ManualResetEventSlim</a>> resetEvents,
	<a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> timeout,
	<a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a> cancellationToken
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function WaitAll ( 
	resetEvents As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/dd270790" target="_blank">ManualResetEventSlim</a>),
	timeout As <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a>,
	cancellationToken As <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> WaitAll(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/dd270790" target="_blank">ManualResetEventSlim</a>^>^ resetEvents, 
	<a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> timeout, 
	<a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a> cancellationToken
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member WaitAll : 
        resetEvents : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/dd270790" target="_blank">ManualResetEventSlim</a>> * 
        timeout : <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> * 
        cancellationToken : <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Threading.WaitHandleExtensions.WaitAll = function(resetEvents, timeout, cancellationToken);
```


#### Parameters
&nbsp;<dl><dt>resetEvents</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/dd270790" target="_blank">ManualResetEventSlim</a>)<br />Collection of <a href="http://msdn2.microsoft.com/en-us/library/dd270790" target="_blank">ManualResetEventSlim</a> elements to operate on.</dd><dt>timeout</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">System.TimeSpan</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> that represents the number of milliseconds to wait, or a <a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a> that represents -1 milliseconds, to wait indefinitely.</dd><dt>cancellationToken</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a> to observe.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` when every <a href="http://msdn2.microsoft.com/en-us/library/dd270790" target="_blank">ManualResetEventSlim</a> element has received a signal; otherwise `false`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/dd270790" target="_blank">ManualResetEventSlim</a>). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*resetEvents* is `null`.</td></tr></table>

## Remarks
Using <a href="http://msdn2.microsoft.com/en-us/library/z6w25xa6" target="_blank">WaitAll(WaitHandle[])</a> will cause all <a href="http://msdn2.microsoft.com/en-us/library/dd270790" target="_blank">ManualResetEventSlim</a> elements to be upgraded to a standard <a href="http://msdn2.microsoft.com/en-us/library/2ssskfws" target="_blank">ManualResetEvent</a>, these overloads allow similar functionality without incurring unconditional inflation of the underlying <a href="http://msdn2.microsoft.com/en-us/library/2ssskfws" target="_blank">ManualResetEvent</a>.

## See Also


#### Reference
<a href="T_GSF_Threading_WaitHandleExtensions">WaitHandleExtensions Class</a><br /><a href="Overload_GSF_Threading_WaitHandleExtensions_WaitAll">WaitAll Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />