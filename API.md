This page describes the XSLT functions provided by the project.


## Parser functions

There are two parsing functions available: 

* `nk:xpath-model` to parse plain XPath expressions.
* `nk:xpath-model-value-template` to parse (attribute or text) value templates.


### `nk:xpath-model`

Function signature:

```xpath
nk:xpath-model($xpath as xs:string) as element()
nk:xpath-model($xpath as xs:string, $config as map(xs:string, item()*)) as element()
nk:xpath-model($xpath as xs:string, $config as map(xs:string, item()*), $fail-on-error as xs:boolean) as element()
```


| Parameter | Default | Type | Description |
|---|---|---|---|
| `$xpath` | `-` | `xs:string` | Plain XPath expression as input. |
| `$config` | `map {'validation-mode': 'lax', 'namespaces': map {}}` | `map(xs:string, item()*)` | Configuration map. See [parser configuration](./API#parser-configuration). |
| `$fail-on-error` | `false()` | `xs:boolean` | If true, the function throws an error if the parsing result is not valid against the model schema. Otherwise it returns an `<ERROR>` element. |

**Return value:** returns an `<expr>` element representing the input expression `$xpath` in the XPath model. In cases of parsing or validation errors an `<ERROR>` element is returned, if `$fail-on-error` is `false`.

### `nk:xpath-model-value-template`


Function signature:

```xpath
nk:xpath-model-value-template($value-template as xs:string) as element()
nk:xpath-model-value-template($value-template as xs:string, $config as map(xs:string, item()*)) as element()
nk:xpath-model-value-template($value-template as xs:string, $config as map(xs:string, item()*), $fail-on-error as xs:boolean) as element()
```


| Parameter | Default | Type | Description |
|---|---|---|---|
| `$value-template` | `-` | `xs:string` | A value template as input. XPath expressions are marked by `{xpath}` |
| `$config` | `map {'validation-mode': 'lax', 'namespaces': map {}}` | `map(xs:string, item()*)` | Configuration map. See [parser configuration](./API#parser-configuration). |
| `$fail-on-error` | `false()` | `xs:boolean` | If true, the function throws an error if the parsing result is not valid against the model schema. Otherwise it returns an `<ERROR>` element. |

**Return value:** returns an `<value-template>` element representing the input value template `$value-template` in the XPath model. In cases of parsing or validation errors an `<ERROR>` element is returned, if `$fail-on-error` is `false`.

### Parser Configuration

The parser configuration is provided by the second function parameter `$config` as map with several possible entries:

| Key | Default | Type | Description |
|---|---|---|---|
| `validation-mode` | `lax` | `xs:string` | In validation mode `lax` the returned model is not validated by the model schema. In mode `strict` the validation is performed. |
| `namespaces` | `map {}` | `map(xs:string, xs:string)` | A prefix/namespace-uri map to specify a prefix binding for used prefixes in the XPath expression.|

## Serializer functions

There are two serializer functions available: 

* `nk:xpath-serializer` to serialize plain XPath expressions.
* `nk:xpath-serializer-hl` to serialize plain XPath expressions with a highlighting function.
* `nk:value-template-serializer` to serialize (attribute or text) value templates.
* `nk:value-template-serializer-hl` to serialize (attribute or text) value templates with a highlighting function.

### `nk:xpath-serializer`

Function signature:

```xpath
nk:xpath-serializer($expr as element(expr)) as xs:string
nk:xpath-serializer($expr as element(expr), $config as map(*)) as xs:string
```

| Parameter | Default | Type | Description |
|---|---|---|---|
| `$expr` | `-` | `element(expr)` | A model representation of an XPath expression. |
| `$config` | `map{}` | `map(*)` | Configuration map. See [serializer configuration](./API#serializer-configuration). |

**Return value:** serializes the input expression in the XPath model (`$expr`) to a string value. With the `$config` the serialization can be influenced. 

### `nk:xpath-serializer-hl`

Function signature:

```xpath
nk:xpath-serializer-hl($expr as element(expr)) as node()*
nk:xpath-serializer-hl($expr as element(expr), $config as map(*)) as node()*
```

| Parameter | Default | Type | Description |
|---|---|---|---|
| `$expr` | `-` | `element(expr)` | A model representation of an XPath expression. |
| `$config` | `map{}` | `map(*)` | Configuration map. See [serializer configuration](./API#serializer-configuration). |


**Return value:** serializes the input expression in the XPath model (`$expr`). With the `$config` the serialization can be influenced. The returned value is a node sequence produced by the [highlighter function](./API#serialization-with-syntax-highlighting) specified in the `$config`.

### `nk:value-template-serializer`

Function signature:

```xpath
nk:value-template-serializer($expr as element(value-template)) as xs:string
nk:value-template-serializer($expr as element(value-template), $config as map(*)) as xs:string
```

| Parameter | Default | Type | Description |
|---|---|---|---|
| `$expr` | `-` | `element(value-template)` | A model representation of a valute template expression. |
| `$config` | `map{}` | `map(*)` | Configuration map. See [serializer configuration](./API#serializer-configuration). |

**Return value:** serializes the input value template in the XPath model (`$expr`) to a string value. With the `$config` the serialization can be influenced. 

### `nk:value-template-serializer-hl`

Function signature:

```xpath
nk:value-template-serializer-hl($expr as element(value-template)) as node()*
nk:value-template-serializer-hl($expr as element(value-template), $config as map(*)) as node()*
```

| Parameter | Default | Type | Description |
|---|---|---|---|
| `$expr` | `-` | `element(value-template)` | A model representation of a value template expression. |
| `$config` | `map{}` | `map(*)` | Configuration map. See [serializer configuration](./API#serializer-configuration). |


**Return value:** serializes the input value template in the XPath model (`$expr`). With the `$config` the serialization can be influenced. The returned value is a node sequence produced by the [highlighter function](./API#serialization-with-syntax-highlighting) specified in the `$config`.

### Serializer Configuration


| Key | Default | Type | Description |
|---|---|---|---|
| `literal-string-quote` | `auto` | `xs:string` | Specifies which quote sign should be used to serialize literal string values. `double` → use always `"`, `single` → use always `'`, `auto` → dependent of the value, prefer `'`. |
| `target-prefixes` | `()` | `map(xs:string, xs:string)?` | Specifies with a namespace-uri/prefix map the prefixes which should be used serializing the QNames of the model. |
| `namespaces` | `map {}` | `map(xs:string, xs:string)?` | Specifies with a prefix/namespace-uri map the prefixes which should be used for serialization of the QNames of the model. Used only if `target-prefixes` is not present. The prefix `#default` is ommitted for element node tests or types. In case of two prefixes for the same namespace it takes the first (in alphabetical order). |
| `highlighter` | `nk:default-highlighter#3` | `function()` | See [highlighting serialization](./API#serialization-with-syntax-highlighting). |
| `spacing-strategy` | `#default` | `xs:string` | Currently there are two spacing strategies available: `#default` → spacing as best guess,  `always` → adds spaces between any operators. |

### Serialization with syntax highlighting

To serialize expressions with a syntax highlighting the functions `nk:xpath-serializer-hl` or `nk:value-template-serializer-hl` should be used. In this cases each model node is serialized at first and then provided to the highlighter function (`$config?highlighter`). The highlighter function should have the signature:

```xpath
function($model-node as node(), $serialized as item()*, $config as map(*)) as node()*
```

| Parameter | Type | Description |
|---|---|---|
| `model-node` | `element()` | The current model node which should be serialized. |
| `$serialized` | `item()*` | The serialization of the the given `$model-node` (inclusive the highlighting result of the children). |
| `$config` | `map(*)` | Configuration which was provided to the serializer function. |

**Return value:** the result sequence of nodes which should represent and markup the serialized `$model-node`.

#### Sample with the default highlighter

The default highlighter create `span` elements for each serialized model node with custom classes.

```xpath
"foo[@bar = 'baz']" 
=> nk:xpath-model() 
=> nk:xpath-serializer-hl()
```

Serialized result with syntax highlighting:

```xml
<span class="expr xpath-hl">
    <span class="locationStep xpath-hl">
        <span class="nodeTest xpath-hl">foo</span>
        <span class="predicate xpath-hl">[<span class="operation xpath-hl">
          <span class="arg xpath-hl">
             <span class="locationStep xpath-hl">
                <span class="axis xpath-hl">@</span>
                <span class="nodeTest xpath-hl">bar</span>
             </span>
          </span>
          <span class="eq xpath-hl"> = </span>
          <span class="arg xpath-hl">
             <span class="string xpath-hl">'baz'</span>
          </span>
       </span>]</span>
    </span>
</span>
```
