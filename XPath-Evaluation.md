
Since version 1.1.0 the XPath Model contains a dynamic evaluation function. It converts a given XPath expression to the XPath model and evaluates it in a given context. An execution context provides static and dynamic context informations like namespace declarations, URI resolvers or a variable context.  


## Motivation

Why do we need an own function to evaluate the XPath expression though there are other ways to evaluate XPath dynamically - for instance with `<xsl:evaluate>`?

The motivation is an XPath evaluation function which evaluates an XPath expression dynamically but can also be extended by overwriting the interpretion of some operations and functions. The target feature would be to evaluate XPath expressions in other tree models than the usually XPath Data Model (XDM). The first candidate was the XML tree of the [X(ml)² project](https://github.com/nkutsche/xmlml).

## Usage

To evaluate an XPath expression the function `xpe:xpath-evaluate` has to be used. The basic function signature is described in [the API](./API#XPath-evaluation-functions). The following sections describes more details about the function parameters.

### Evaluation Context

The evaluation context is provided as first function argument (`$context`). If the context is an empty sequence the evaluation context is empty. Usually the given XDM value is handled *as it self*. In case of [XDM Alias Representations](#XDM-Alias-Representations) an effected item has to be provided in the alias representation form.


### XPath Expression

The XPath expression to be evaluated has to be provided as second function argument (`$xpath`). The value must be a valid XPath expression as `xs:string`. That's it.

### Execution Context

The execution context is provided as third function argument from type `map(*)`. The map provides informations and (custom) implementations for the [static](https://www.w3.org/TR/xpath-31/#static_context) and [dynamic](https://www.w3.org/TR/xpath-31/#eval_context) Context of the XPath evaluation process. 

Usefull samples are:

* Declaration of variables and namespaces
* Specify custom URI resolver to be used for example in the `fn:doc` function.
* Overwrite one or more build-in functions by custom implementations
* Provide custom functions

By default the execution context is an empty map (`map{}`). For all map fields the default behavior is used.

The possible map fields are described bellow.


#### Static Base URI

* **Key:** `base-uri`
* **Type:** `xs:anyURI?`
* **Description:** Defines the static base URI wich is returned by the `fn:static-base-uri()` function. Also other funtions is using the static base URI.
* **Default behavior:** The static base URI of the underlying XSLT process is used. 
* **Affected functions:**
    * `fn:static-base-uri`
    * `fn:resolve-uri`
    * `fn:doc`
    * `fn:uri-collection`
    * `fn:unparsed-text`
    * `fn:json-to-xml`
    * `fn:parse-xml`


#### Decimal Formats

* **Key:** `decimal-formats`
* **Type:** `map(xs:string, item())*`
* **Description:** Defines additional decimal formats for the functions `fn:format-number`. Each map must contain key-value pairs where the key is a valid attribute name of an `xsl:decimal-format` element and the corresponding value a valid value regarding the XSLT 3.0 specification. The value of the `name` entry *must be* a QName. It is used to find the decimal format references which are provided as third function arguments of `fn:format-number`. If a decimal format with a matching name is not provided by this field the implementation will use a matching decimal format of the underlying XSLT process. If there is no matching format defined the funtion `fn:format-number` will throw an exception. 
* **Default behavior:** No additional decimal formats are defined. The decimal formats of the underlying XSLT process are used (if available). 
* **Affected functions:**
    * `fn:format-number`


#### Default Calendar

* **Key:** `default-calendar`
* **Type:** `xs:string`
* **Description:** If no specific calender informations are provided to the affected function this calender is used. The value must be a valid value for the `$calender` parameter of the affected functions.
* **Default behavior:** Using the default calendar of the underlying XSLT processor. 
* **Affected functions:**
    * `fn:format-date`
    * `fn:format-time`
    * `fn:format-dateTime`
    
#### Default Collation

* **Key:** `default-collation`
* **Type:** `xs:string`
* **Description:** The default collation is always used if values are compared by an XPath function. The affected functions have always an optional parameter to provide a specific collation. If this parameter is omitted or an empty sequence is provided as collation, the default collation is used. 
* **Default behavior:** Using the default collation of the underlying XSLT processor. 
* **Affected functions:**
    * `fn:compare`
    * `fn:starts-with`
    * `fn:ends-with`
    * `fn:substring-before`
    * `fn:substring-after`
    * `fn:distinct-values`
    * `fn:index-of`
    * `fn:deep-equal`
    * `fn:max`
    * `fn:min`
    * `fn:default-collation`


#### Default Language

* **Key:** `default-language`
* **Type:** `xs:string` (must castable as `xs:language`)
* **Description:** If no specific language informations are provided to the affected function this language is used. The value must be valid values for the `$language` parameter of the affected functions.
* **Default behavior:** Using the default language of the underlying XSLT processor. 
* **Affected functions:**
    * `fn:format-date`
    * `fn:format-time`
    * `fn:format-dateTime`
    * `fn:format-integer`


#### Default Place

* **Key:** `default-place`
* **Type:** `xs:string`
* **Description:** If no specific location information are provided to the affected function this location is used. The value must be valid values for the `$place` parameter (some documentations are using `$country` as parameter name) of the affected functions.
* **Default behavior:** Using the default place of the underlying XSLT processor. 
* **Affected functions:**
    * `fn:format-date`
    * `fn:format-time`
    * `fn:format-dateTime`
    * `fn:format-integer`

#### Environment Variables

* **Key:** `environment-variables`
* **Type:** `map(xs:string, xs:string)`
* **Description:** provides available environment variables. The value must be a map in which each entry with a *name-value pair* stands for an environment variable.
* **Default behavior:** Using available environment variables of the underlying XSLT processor. This happens only if the field `environment-variables` is omitted. If the field `environment-variables` contains an empty map no environment variables would be available. 
* **Affected functions:**
    * `fn:available-environment-variables`
    * `fn:environment-variable`

#### Variables

* **Key:** `variable-context`
* **Type:** `map(xs:QName, item()*)`
* **Description:** Reference to the [variable values of the XPath dynamic context](https://www.w3.org/TR/xpath-31/#dt-variable-values). It maps a variable value to a variable name. Variable references (`$variable_name`) may use the corresponding value if it does not reference to an inline variable (`let $x ...`, `for $x ...`) or function parameter (`function($x){...}`).
* **Default behavior:** No variable values are available.


#### Extension Functions

* **Key:** `extension-functions`
* **Type:** `map(xs:QName, map(*)*)`
* **Description:** See below.
* **Default behavior:** No function will be overwritten.
* **Affected functions:** Any function can be affected.

See [Overwrite XPath Functions](#Overwrite-XPath-Functions).

#### Extension Operators

* **Key:** `extension-operators`
* **Type:** `map(xs:string, map(*)*)`
* **Description:** See below.
* **Default behavior:** No operator will be overwritten.
* **Affected functions:** No function is affected.

See [Overwrite XPath Operators](#Overwrite-XPath-Operators).

#### Position

* **Key:** `position`
* **Type:** `xs:integer?`
* **Description:** References to the [context position](https://www.w3.org/TR/xpath-31/#dt-context-position).
* **Default behavior:** If an evaluation context is present, the default position is `1`. Otherwise there is no context position.
* **Affected functions:**
    * `fn:position`

#### Context Size (Last)

* **Key:** `last`
* **Type:** `xs:integer?`
* **Description:** References to the [context size](https://www.w3.org/TR/xpath-31/#dt-context-size).
* **Default behavior:** If a context is present, the default context size is `1`. Otherwise there is no context size.
* **Affected functions:**
    * `fn:last`

#### Namespace map

* **Key:** `namespaces`
* **Type:** `map(xs:string, xs:string)`
* **Description:** The namespace map is used for parsing the XPath expression (`$xpath`) to the XPath Model. This context field is passed as an equivalent field of the [XPath parser configuration map](./API#parser-configuration). The namespace map is also used for the arguments of the affected functions which are dependent of the namespace context.
* **Default behavior:** An empty map is used as namespace map. No spaces are declared.
* **Affected functions:**
    * `fn:format-number` (for resolving the decimal-format name to a QName)
    * `xs:QName`

#### URI Resolver

* **Key:** `uri-resolver`
* **Type:** `function($relative as xs:string?, $baseUri as xs:string) as document-node()?`
* **Description:** The URI resolver is used to redirect URI requests of the affected functions. A custom URI resolver implementation is provided as function with two parameters which has to resolve a given URI as first argument against a base URI (second argument) and have to return the requested document. An empty sequence as return value means, that the default URI resolver shall be used (as described in the default behavior).
* **Default behavior:** The [URI mapper](#URI-Mapper) (or the default URI Mapper) is used to resolve the given URI against the base URI. The underlying XSLT process is used to request the document resource for the resolved URI as document node.
* **Affected functions:**
    * `fn:doc`
    * `fn:doc-available`
    * `fn:collection`

#### Unparsed Text Resolver

* **Key:** `unparsed-text-resolver`
* **Type:** `function(xs:string?, xs:string, xs:string?) as xs:string?`
* **Description:** The Unparsed Text Resolver is used to redirect URI requests of the affected functions. A custom Unparsed Text Resolver implementation is provided as function with three parameters which has to resolve a given URI as first argument against a base URI (second argument) and have to return the requested text content. The third argument may provides an expected encoding. An empty sequence as return value means, that the default Unparsed Text Resolver shall be used (as described in the default behavior).
* **Default behavior:** The [URI mapper](#URI-Mapper) (or the default URI Mapper) is used to resolve the given URI against the base URI. The underlying XSLT process is used to request the unparsed text resource for the resolved URI as xs:string. 
* **Affected functions:**
    * `fn:unparsed-text`
    * `fn:unparsed-text-lines`
    * `fn:unparsed-text-available`

#### URI Collection Resolver

* **Key:** `uri-collection-resolver`
* **Type:** `function(xs:string?, xs:string) as xs:anyURI*`
* **Description:** The URI Collection Resolver is used to redirect URI requests of the affected functions. A custom URI Collection Resolver implementation is provided as function with two parameters which has to resolve a given URI as first argument against a base URI (second argument) and have to return the requested collection of URIs.
* **Default behavior:** The [URI mapper](#URI-Mapper) (or the default URI Mapper) is used to resolve the given URI against the base URI. The underlying XSLT process is used to request the collection resource for the resolved URI as a sequence of URIs. 
* **Affected functions:**
    * `fn:uri-collection`
    * `fn:collection`


#### URI Mapper

* **Key:** `uri-mapper`
* **Type:** `function($relative as xs:string, $baseUri as xs:string) as xs:anyURI`
* **Description:** The URI mapper function is used to provide a default resolving for URIs. The default implementations of the [URI Resolver](#URI-Resolver), [Unparsed Text Resolver](#Unparsed-Text-Resolver) and [URI Collection Resolver](#URI-Collection-Resolver) are using this mapper to resolve URIs (`$relative`) against a base URI (`$baseUri`).
* **Default behavior:** The default URI mapper is `fn:resolve-uri#2`.
* **Affected functions:**
    * `fn:doc`
    * `fn:doc-available`
    * `fn:collection`
    * `fn:uri-collection`
    * `fn:unparsed-text`
    * `fn:unparsed-text-lines`
    * `fn:unparsed-text-available`


### XDM Alias Representations

One of the main reasons to use the XPath engine is to apply XPath expressions on structures which are not simple XDM items (for this you could use any other XPath implementation). Of course the input (context, variable values, ...) and output (return value) of the XPath engine must be XDM items, but you may want to use some XDM items are representing other objects. For instance you could define that all nodes are represented as maps with the regarding informations as specific entries.

In such cases of alias representations you need to overwrite all functions which expects the affected types as parameter type or returns them. You also may need to overwrite some operator implementations which has to handle the affected types. At least the operator `instance-of` should get an custom implementation. If XML nodes are represented as other XDM values additionally the public function `xpe:tree-walk` has to be overwritten. 

One case of alias representation is allready in the basic engine: the function item representation.

#### Function Item Representation

A function item is always represented as `map(*)` with an entry `type` with a QName `xpf:function` as value. The map contains the following entries:

| Key | Type | Description |
|--|--|--|
| `type` | `xs:QName` | Static value `xpf:function`. Identifier of function item representations. |
| `function` | `function(*)` | The underlying XDM function item. |
| `name` | `xs:QName?` | The function name as QName. |
| `arity` | `xs:integer` | The number of function parameters. |
| `arg-types` | `element(itemType)*` | A sequence of sequence type declarations: For each function parameter the declaration of the expected argument sequence type. Each `itemType` element must be valid to the XPath Model schema. |
| `return-type` | `element(itemType)` | A sequence type declaration for the expected function return value. The `itemType` element must be valid to the XPath Model schema. |

**Note:** The API function `xpe:create-function-item` (visibility: `final`) creates such a function item representation.

### Overwrite XPath Functions

To overwrite the behavior of one or more XPath build-in function the execution context map has to contain an entry with the key `extension-functions` and a map as value. This  map is required to be from type `map(xs:QName, map(*)*)` and should contain for each overwritten function an entry with the function name as key and one or more *function item representations* (see above) as value. Each of this function item representations needs to have a different arity. Instead of the build-in function these function items are invoked if a matching function call/lookup for the regarding function name and arity is applied by the XPath expression.

#### Overwrite build-in functions in other namespaces than `fn`?

It is also allowed to overwrite build-in functions in any other namespace, like:

* `xs` – `http://www.w3.org/2001/XMLSchema`
* `array` – `http://www.w3.org/2005/xpath-functions/array`
* `map` – `http://www.w3.org/2005/xpath-functions/map`
* `math` – `http://www.w3.org/2005/xpath-functions/math`

#### Define custom functions

It is not required to overwrite XPath build-in functions by the `extension-functions` map. It is also allowed to define additional functions by any QName. You may use your own namespace, the `fn` namespace (`http://www.w3.org/2005/xpath-functions`) or one of the other pre-defined namespaces (see above). Note, that for a function lookup with an unprefixed function name the default namespace `http://www.w3.org/2005/xpath-functions` is used in XPath.

Example:

To define a custom function `fn:siblings` with the signature `fn:siblings(node()?) as node()*` the XPath evaluation call could be the following:

```xquery
xpe:xpath-evaluate(
    $context, 
    '/root/foo/siblings(.)',
    map {
        'extension-functions' : map{
            QName('http://www.w3.org/2005/xpath-functions', 'siblings') :
            map {
                'type' : QName('http://www.nkutsche.com/xmlml/xpath-engine/functions', 'function'),
                'name' : QName('http://www.w3.org/2005/xpath-functions', 'siblings'),
                'arity' : 1,
                'arg-types' : nk:xpath-type-model('node()?'),
                'return-type' : nk:xpath-type-model('node()*'),
                'function' : function($context as node()?) 
                as node()* {
                    (: implement here your fn:siblings function. E.g.: :)
                    $context/(following-sibling::node() | preceding-sibling::node())
                }
            }
        }
    }
)
```

#### Datatype differences

In case of alias representations the function parameters or return values of the underlying function may different to the represented type. For instance you specify, that a document node has to be represented by an element `<document>`. In this case you have to overwrite (beside of others) the function `doc(xs:string) as document-node()?`. The expected return type is `document-node()` (origin type) but your implementation should return `element(document)?` (alias type).

For the extension function definition this means that the implementation function returns the alias type but the return type definition (field `return-type`) should define the origin type.

```xquery
xpe:xpath-evaluate(
    $context, 
    'doc("path/to/file.xml")',
    map {
        'extension-functions' : map{
            QName('http://www.w3.org/2005/xpath-functions', 'doc') :
            map {
                'type' : QName('http://www.nkutsche.com/xmlml/xpath-engine/functions', 'function'),
                'name' : QName('http://www.w3.org/2005/xpath-functions', 'doc'),
                'arity' : 1,
                'arg-types' : nk:xpath-type-model('xs:string'),
                'return-type' : nk:xpath-type-model('document-node()?'),
                'function' : function($arg as xs:string) 
                as element(document)? {
                    (: implement here your fn:doc function. :)
                }
            },
            ...            
        }
    }
)
```

#### Context dependency

Some functions may need to have access to the XPath execution context. This can be provided as first argument of the function. To let the engine know that the underlying function implementation has an additional parameter where the execution context is expected (as map), the function item representation map (see above) must have an additional entry `context-dependent` with a boolean `true` as value.

Example:

To overwrite the function `fn:current-dateTime#0` with the signature `fn:current-dateTime() as xs:dateTime` the XPath evaluation call could be the following:

```xquery
xpe:xpath-evaluate(
    $context, 
    'current-dateTime()',
    map {
        'my-current-dateTime' : xs:dateTime('2024-04-30T10:10:10'),
        'extension-functions' : map{
        QName('http://www.w3.org/2005/xpath-functions', 'current-dateTime') :
            map {
                'context-dependent' : true(),
                'type' : QName('http://www.nkutsche.com/xmlml/xpath-engine/functions', 'function'),
                'name' : QName('http://www.w3.org/2005/xpath-functions', 'current-dateTime'),
                'arity' : 0,
                'arg-types' : (),
                'return-type' : nk:xpath-type-model('xs:dateTime'),
                'function' : function($exec-context as map(*)) 
                    as xs:dateTime {
                        $exec-context?my-current-dateTime
                    }
            }
        }
    }
)
```

Note, that the arity is `0` and there are an empty sequenc in `arg-types` but the underlying function has a parameter `function($exec-context as map(*))`. The engine will be provide the execution context automatically as an additional argument, if the field `context-dependent` is `true`.

### Overwrite XPath Operators

Similar to the functions also some operators can be overwritten. The entry in the excution context map for this has the key `extension-operators`. The value is a map from type `map(xs:string, function(*))`. 

In oposite to the functions operators can be overwritten only and the identifier of the operators are a pre-defined set of possible keys for this map. The value is a raw function (not a function item representation) and must have three parameters. The first is always from type `map(*)` and expects the execution context. The other both parameters expects the left- and right-hand operands of the given operator. Only operators with two operands can be overwritten. 

The bellow table shows the possible operators which can be overwritten, the required keys and function signatures.

| Key | XPath operator | Function signature |
|--|--|--|
| `or` | `or` | `f(map(*), item()*, item()*) as xs:boolean` |
| `and` | `and` | `f(map(*), item()*, item()*) as xs:boolean` |
| `union` | `union` | `f(map(*), node()*, node()*) as node()*` |
| `intersect` | `intersect` | `f(map(*), node()*, node()*) as node()*` |
| `except` | `except` | `f(map(*), node()*, node()*) as node()*` |
| `concat` | `||` | `f(map(*), item(), item()) as xs:string` |
| `sequence#comma` | `,` | `f(map(*), item()*, item()*) as item()*` |
| `compare#gt` | `>` | `f(map(*), item()*, item()*) as xs:boolean` |
| `compare#lt` | `<` | `f(map(*), item()*, item()*) as xs:boolean` |
| `compare#ge` | `>=` | `f(map(*), item()*, item()*) as xs:boolean` |
| `compare#le` | `<=` | `f(map(*), item()*, item()*) as xs:boolean` |
| `compare#eq` | `=` | `f(map(*), item()*, item()*) as xs:boolean` |
| `compare#ne` | `!=` | `f(map(*), item()*, item()*) as xs:boolean` |
| `value-compare#gt` | `gt` | `f(map(*), item()?, item()?) as xs:boolean?` |
| `value-compare#lt` | `lt` | `f(map(*), item()?, item()?) as xs:boolean?` |
| `value-compare#ge` | `ge` | `f(map(*), item()?, item()?) as xs:boolean?` |
| `value-compare#le` | `le` | `f(map(*), item()?, item()?) as xs:boolean?` |
| `value-compare#eq` | `eq` | `f(map(*), item()?, item()?) as xs:boolean?` |
| `value-compare#ne` | `ne` | `f(map(*), item()?, item()?) as xs:boolean?` |
| `node-compare#gt` | `>>` | `f(map(*), node()?, node()?) as xs:boolean?` |
| `node-compare#lt` | `<<` | `f(map(*), node()?, node()?) as xs:boolean?` |
| `node-compare#eq` | `is` | `f(map(*), node()?, node()?) as xs:boolean?` |
| `to` | `to` | `f(map(*), xs:integer?, xs:integer?) as xs:integer*` |
| `plus` | `+` | `f(map(*), item()?, item()?) as item()?` |
| `minus` | `-` | `f(map(*), item()?, item()?) as item()?` |
| `x` | `*` | `f(map(*), item()?, item()?) as item()?` |
| `mod` | `mod` | `f(map(*), item()?, item()?) as item()?` |
| `div` | `div` | `f(map(*), item()?, item()?) as item()?` |
| `idiv` | `idiv` | `f(map(*), item()?, item()?) as item()?` |
| `instance-of` | `instance of` | `f(map(*), item()*, element(itemType)) as xs:boolean` |
| `treat-as` | `treat as` | `f(map(*), item()*, element(itemType)) as item()*` |

Additional remarks:

* If the third parameter in the function signature is from type `element(itemType)`, the right-hand operand is a sequence type definition [as known in the XPath model](./Operations#Type-Operations).
* New operators can not be defined.
* The custom implementation just have to handle two operands. The XPath engine cares for the cases of multiple connected operations using the same or different operators. 
