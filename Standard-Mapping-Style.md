# Standard Mapping Style

Standard mapping style is a [[mapping style|Mapping Styles]] used by Jsonix by default.

* [Root element](#root-element)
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

# Root element

Example.

XML:

```xml
<value attribute="check">test</value>
```

JS:

```javascript
{
	name : { localPart : "value", namespaceURI : "", prefix : "" },
	value : {
		value : "test",
		attribute : "check"
	}
}
```

# Character content

## Value property

Example.

Fragment of the mapping:

```javascript
{
	name: "value",
	typeInfo: "String",
	type: "value"
}
```

XML:

```xml
<value attribute="check">test</value>
```

JS:

```javascript
{
	value : "test"
}
```

# Attributes

## Attribute property

Example.

Fragment of the mapping:

```javascript
{
	name: "string",
	attributeName: "string",
	type: "attribute"
}
```

XML:

```xml
<attribute string="zero" integers="1 2">test</attribute>
```

JS:

```javascript
{
	string : "zero"
}
```

## Any attribute property

Example.

Fragment of the mapping:

```javascript
{
	name: "otherAttributes",
	type: "anyAttribute"
}
```

XML:

```xml
<anyAttribute xmlns:a="urn:a" xmlns:b="urn:b" a:a="a" b:b="b">test</anyAttribute>
```

JS:

```javascript
{
	otherAttributes : {
		"{http://www.w3.org/2000/xmlns/}a" : "urn:a",
		"{http://www.w3.org/2000/xmlns/}b" : "urn:b",
		"{urn:a}a" : "a",
		"{urn:b}b" : "b"
	}
}
```

# Elements

## Element property

Fragment of the mapping:

```javascript
{
	type: "element",
	name: "element",
	elementName: "element",
	typeInfo: "String"
}
```

XML:

```xml
<element><element>one</element></element>
```

JS:

```javascript
{
	element : "one"
}
```

## Elements property

Fragment of the mapping:

```javascript
{
	name: "stringOrInteger",
	collection: true,
	elementTypeInfos: [{
		elementName: "string",
		typeInfo: "String"
	}, {
		elementName: "integer",
		typeInfo: "Integer"
	}],
	type: "elements"
}
```

XML:

```xml
<elements><string>one</string><integer>2</integer></elements>
```

JS:

```javascript
{
	stringOrInteger : [ "one", 2 ]
}
```

## Element map property

Fragment of the mapping:

```javascript
{
	name : "element",
	type : "elementMap",
	key : { name : "key", type : "attribute" },
	value : { name : "value", type : "value" }
}
```

XML:

```xml
<elementMap><element key="one">earth</element><element key="two">wind</element></elementMap>
```

JS:

```javascript
{
	one : "earth",
	two : "wind"
}
```

## Element reference property

Fragment of the mapping:

```javascript
{
	name: "base",
	collection: true,
	elementName: "base",
	typeInfo: "Zero.BaseType",
	type: "elementRef"
}
```

XML:

```xml
<elementRef><base><alpha>one</alpha><beta>2</beta></base></elementRef>
```

JS:

```javascript
{
	base : [ {
		name : { localPart : "base", namespaceURI : "", prefix : "" },
		value : {
			alpha : "one",
			beta : [ 2 ]
		}
	} ]
}
```

## Element references property

Fragment of the mapping:

```javascript
{
	name: "alphaOrBeta",
	collection: true,
	elementTypeInfos: [{
		elementName: "beta",
		typeInfo: "Zero.ValueType"
	}, {
		elementName: "alpha",
		typeInfo: "Zero.ValueType"
	}],
	type: "elementRefs"
}
```

XML:

```xml
<elementRefs><alpha>one</alpha><beta>2</beta></elementRefs>
```

JS:

```javascript
{
	alphaOrBeta : [ {
		name : { localPart : "alpha", namespaceURI : "", prefix : "" },
		value : {
			value : "one"
		}
	}, {
		name : { localPart : "beta", namespaceURI : "", prefix : "" },
		value : {
			value : "2"
		}
	} ]
}
```

## Any element property

Fragment of the mapping:

```javascript
{
	name: "any",
	domAllowed: true,
	typedObjectAllowed: true,
	type: "anyElement"
}
```

XML:

```xml
<anyElementLax><string>test</string></anyElementLax>
```

JS:

```javascript
{
	any : {
		name : { localPart : "string", namespaceURI : "", prefix : "" },
		value : "test"
	}
}
```