# Encoder.encode(*T*) Method 
 

\[Missing <summary> documentation for "M:GSF.ASN1.Coders.Encoder.encode``1(``0,System.IO.Stream)"\]

**Namespace:**&nbsp;<a href="N_GSF_ASN1_Coders">GSF.ASN1.Coders</a><br />**Assembly:**&nbsp;GSF.ASN1 (in GSF.ASN1.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void encode<T>(
	T obj,
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> stream
)

```

**VB**<br />
``` VB
Public Overridable Sub encode(Of T) ( 
	obj As T,
	stream As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>
)
```

**C++**<br />
``` C++
public:
generic<typename T>
virtual void encode(
	T obj, 
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ stream
)
```

**F#**<br />
``` F#
abstract encode : 
        obj : 'T * 
        stream : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> -> unit 
override encode : 
        obj : 'T * 
        stream : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> -> unit 
```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: *T*<br />\[Missing <param name="obj"/> documentation for "M:GSF.ASN1.Coders.Encoder.encode``1(``0,System.IO.Stream)"\]</dd><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />\[Missing <param name="stream"/> documentation for "M:GSF.ASN1.Coders.Encoder.encode``1(``0,System.IO.Stream)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:GSF.ASN1.Coders.Encoder.encode``1(``0,System.IO.Stream)"\]</dd></dl>

#### Implements
<a href="M_GSF_ASN1_IEncoder_encode__1">IEncoder.encode(T)(T, Stream)</a><br />

## See Also


#### Reference
<a href="T_GSF_ASN1_Coders_Encoder">Encoder Class</a><br /><a href="N_GSF_ASN1_Coders">GSF.ASN1.Coders Namespace</a><br />