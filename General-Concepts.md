This page describes general concepts in the XPath Model.

## Brackets

Brackets are only implicit represented in the model. In the model the XML hierarchy describes the prescedence order of sub expressions. Brackets which does not have any semantic meaning have no representation in the model tree.

See also on [Operation page](./Operations#brackets).

## QNames and Namespaces

Node tests, function calls or variable references may have names in specific namespaces by using a prefix. As XPath does not include a namespace binding for prefixes this information needs to be provided on configuration level.

### QName representation

In the model a qualified name is represented as `name` attribute. For the namespace binding the XML namespace nodes are used:

XPath:
```xpath
$foo:bar
```

Model:
```xml
<expr xmlns:foo="http://www.nkutsche.com/">
   <varRef name="foo:bar"/>
</expr>
```

### Braced URI Literal Syntax

As alternative the `name` attribute can also contain the braced URI literal syntax:

XPath:

```xpath
Q{foo.com}bar
```

Model:
```xml
<locationStep axis="child">
   <nodeTest name="Q{foo.com}bar" kind="element"/>
</locationStep>
```

### Wildcards

Node tests can also contain wildcard expressions to match on multiple nodes. 

If there are no restrictions for the node name (`*`, `node()`, `element()`, etc.) the name attribute is ommitted:

XPath:
```xpath
@*
```

Model:
```xml
<locationStep axis="attribute">
   <nodeTest kind="attribute"/>
</locationStep>
```

If there are restriction on the namespace or local name (`pfx:*` or `*:foo`) the wildcard expressions are taken over unchanged:

XPath:
```xpath
preceding::*:foo
```

Model:
```xml
<locationStep axis="preceding">
   <nodeTest name="*:foo" kind="element"/>
</locationStep>
```

## Abbreviations

Abbreviations are very helpful in XPath to avoid long expressions. As the XPath Model is not designed to write expressions in it but to express the meaning of an expression it does not map the abbreviations to specific structures. On the contrary, it resolves any abbreviations to their semantic meaning:

XPath:
```xpath
//foo
```

Model:
```xml
<operation type="step">
   <slash/>
   <arg>
      <locationStep axis="descendant-or-self">
         <nodeTest kind="node"/>
      </locationStep>
   </arg>
   <slash/>
   <arg>
      <locationStep axis="child">
         <nodeTest name="foo" kind="element"/>
      </locationStep>
   </arg>
</operation>
```

## Comments

Comments are represented in XPath as `(: ... :)`. For the model they are converted into XML comments. As not any position in an XPath expression has a corresponding position in the model tree they are just placed to a best guess.

XPath:
```xpath
sum (: first comment :) ( (: second comment :) (1, 2, 3) )
```

Model:
```xml
<function-call>
   <function name="sum"/>
   <!-- first comment -->
   <!-- second comment -->
   <arg>...</arg>
</function-call>
```