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

TODO

# Character content

## Value property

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

Example.

Fragment of the mapping:

```javascript
{
	name: 'otherAttributes',
	type: 'anyAttribute'
}
```

# Elements

## Element property

Fragment of the mapping:

```javascript
TODO
```

XML:

```xml
<element><element>one</element><elements>two</elements><elements>three</elements><item>four five</item><items>six seven</items><items>eight nine</items></element>
```

JS:

```javascript
TODO
```

## Elements property

Fragment of the mapping:

```javascript
TODO
```

XML:

```xml
<elements><string>one</string><integer>2</integer><integer>3</integer><string>four</string></elements>
```

JS:

```javascript
TODO
```

## Element map property

Fragment of the mapping:

```javascript
TODO
```

XML:

```xml
TODO
```

JS:

```javascript
TODO
```

## Element reference property

Fragment of the mapping:

```javascript
TODO
```

XML:

```xml
<elementRef><base><alpha>one</alpha><beta>2</beta></base></elementRef>
```

JS:

```javascript
TODO
```

## Element references property

Fragment of the mapping:

```javascript
TODO
```

XML:

```xml
<elementRefs><alpha>one</alpha><beta>2</beta></elementRefs>
```

JS:

```javascript
TODO
```

## Any element property

Fragment of the mapping:

```javascript
TODO
```

XML:

```xml
<anyElementLax><string>test</string></anyElementLax>
```

JS:

```javascript
TODO
```