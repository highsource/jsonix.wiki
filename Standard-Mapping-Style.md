# Standard Mapping Style

Standard mapping style is a [[mapping style|Mapping Styles]] used by Jsonix by default.

* [Root element](#root-element)
* [Complex type](#complex-type)
* Character content
  * [Value property](#value-property)
* Attributes
  * [Attribute property](#attribute-property)
  * [Any attribute property](#any-attribute-property)
* Elements
  * [Element property](#element-property)
  * [Elements property](#elements-property)
  * [Element map property](#element-map-property)
  * [Element reference property](#element-reference-property)
  * [Element references property](#element-references-property)
  * [Any element property](#any-element-property)
* [Enum](#enum)

# Root element

Root element is mapped to the following structure:

```javascript
{
        // Name is a qualified name of the element
	name : { namespaceURI : ..., localPart : ..., prefix : ... },
	// Content value
	value : { ... }
}
```

Example.

XML:

```xml
<value attribute="check">test</value>
```

JS:

TODO

# Complex type

Complex type is represented by a JavaScript object. Each of the properties of the complex type is represented by a property of this object.

Example.

XML:

```xml
<extended><alpha>one</alpha><beta>2</beta><gamma>urn:three</gamma></extended>
```

JS:

TODO

# Character content
## Value property

Value property is mapped to property of the JavaScript object with the same name as declared in the mapping.

Example.

Fragment of the mapping:

```javascript
{
	name: 'value',
	typeInfo: 'String',
	type: 'value'
}
```

XML:

```xml
<value attribute="check">test</value>
```

JS:

TODO

# Attributes

## Attribute property

Attribute property is mapped to property of the JavaScript object with the same name as declared in the mapping.

Example.

Fragment of the mapping:

```javascript
{
	name: 'string',
	attributeName: 'string',
	type: 'attribute'
}
```

XML:

```xml
<attribute string="zero" integers="1 2">test</attribute>
```

JS:

TODO


## Any attribute property

Any attribute property is mapped to property of the JavaScript object with the same name as declared in the mapping
# Elements
## Element property
## Elements property
## Element map property
## Element reference property
## Element references property
## Any element property
# Enum