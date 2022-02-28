This page shows some examples how XPath expressions are represented in the model.


## Location Steps

XPath: 

```xpath
foo (:or child::foo, child::element(foo):)
```

Model:

```xml
<locationStep axis="child">
   <nodeTest name="foo" kind="element"/>
</locationStep>
```

### with Predicate

XPath:
```
foo[@bar]
```

Model:
```xml
<locationStep axis="child">
   <nodeTest name="foo" kind="element"/>
   <predicate>
      <locationStep axis="attribute">
         <nodeTest name="bar" kind="attribute"/>
      </locationStep>
   </predicate>
</locationStep>
```

## Operations

### Step Operations

XPath:
```
foo/bar
```

Model:
```xml
<operation type="step">
   <arg>
      <locationStep axis="child">...</locationStep>
   </arg>
   <slash/>
   <arg>
      <locationStep axis="child">...</locationStep>
   </arg>
</operation>
```

XPath:
```
foo/bar/baz
```

Model:
```xml
<operation type="step">
   <arg>
      <locationStep axis="child">...</locationStep>
   </arg>
   <slash/>
   <arg>
      <locationStep axis="child">...</locationStep>
   </arg>
   <slash/>
   <arg>
      <locationStep axis="child">...</locationStep>
   </arg>
</operation>
```

### Compare Operations


XPath:
```
foo = bar
```

Model:
```xml
<operation type="compare">
   <arg>
      <locationStep axis="child">...</locationStep>
   </arg>
   <eq/>
   <arg>
      <locationStep axis="child">...</locationStep>
   </arg>
</operation>
```


XPath:
```
foo eq bar
```

Model:
```xml
<operation type="value-compare">
   <arg>
      <locationStep axis="child">...</locationStep>
   </arg>
   <eq/>
   <arg>
      <locationStep axis="child">...</locationStep>
   </arg>
</operation>
```


XPath:
```
foo is bar
```

Model:
```xml
<operation type="node-compare">
   <arg>
      <locationStep axis="child">...</locationStep>
   </arg>
   <eq/>
   <arg>
      <locationStep axis="child">...</locationStep>
   </arg>
</operation>
```

## Function calls

XPath:
```
concat(foo, bar, baz)
```

Model:
```xml
<function-call>
   <function name="concat"/>
   <arg>
      <locationStep axis="child">...</locationStep>
   </arg>
   <arg>
      <locationStep axis="child">...</locationStep>
   </arg>
   <arg>
      <locationStep axis="child">...</locationStep>
   </arg>
</function-call>
```


## Literals

### Strings

XPath:
```
'foo'
```

Model:
```xml
<string value="foo"/>
```

### Integers

XPath:
```
123
```

Model:
```xml
<integer value="123"/>
```

### Decimals

XPath:
```
12.3
```

Model:
```xml
<decimal value="12.3"/>
```


## Other

### Variable References

XPath:
```
$var
```

Model:
```xml
<varRef name="var"/>
```

### Self

XPath:
```
.
```

Model:
```xml
<self/>
```

### Root

XPath:
```
/
```

Model:
```xml
<root/>
```

### Empty Sequence

XPath:
```
()
```

Model:
```xml
<empty/>
```