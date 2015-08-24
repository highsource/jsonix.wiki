# Simplified Mapping Style

Simplified [[mapping style|Mapping Styles]] differs from the [[standard mapping style]] in the way the root element and element references are mapped. Instead of using `name`/`value` structure:

```javascript
{ name : <elementName>, value: <elementValue> }
```

the simplified mapping style just does

```javascript
{ <elementName> : <elementValue> }
```

The `<elementName>` is turned into string using the [[configured namespace prefixes|Configuring namespace prefixes]].
This also applies to the [any attribute property](#any-attribute-property).

**Important note.** Make sure to [[configure|Configuring namespace prefixes]] the namespace prefixes you use in property names. Otherwise you'll get `Element [my:element] is not known in this context.` kind of errors when trying to marshall.

* [Root element](#root-element)
* Attributes
  * [Any attribute property](#any-attribute-property)
* Elements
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
	value : {
		value : "test",
		attribute : "check"
	}
}
```

# Attributes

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
		"xmlns:a" : "urn:a",
		"xmlns:b" : "urn:b",
		"a:a" : "a",
		"b:b" : "b"
	}
}
```

# Elements

## Element reference property

Fragment of the mapping:

```javascript
{
	name: 'base',
	collection: true,
	elementName: 'base',
	typeInfo: 'Zero.BaseType',
	type: 'elementRef'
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
		base : {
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
	name: 'alphaOrBeta',
	collection: true,
	elementTypeInfos: [{
		elementName: 'beta',
		typeInfo: 'Zero.ValueType'
	}, {
		elementName: 'alpha',
		typeInfo: 'Zero.ValueType'
	}],
	type: 'elementRefs'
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
		alpha : {
			value : "one"
		}
	}, {
		beta : {
			value : "2"
		}
	} ]
}
```

## Any element property

Fragment of the mapping:

```javascript
{
	name: 'any',
	domAllowed: true,
	typedObjectAllowed: true,
	type: 'anyElement'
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
		string : "test"
	}
}
```