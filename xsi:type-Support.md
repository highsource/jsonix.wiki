# xsi:type support

Jsonix supports the [`xsi:type`](http://www.w3.org/TR/xmlschema-1/#xsi_type) attribute.

## Unmarshalling

When unmarshalling, Jsonix checks, if an XML element has `xsi:type` element declared. If it does, then the value of this attribute will be parsed as a [[qualified name|Qualified Names]]. Thenn Jsonix will try to find a type by this name in the current context an use this type for unmarshalling.

## Marshalling

When marshalling, Jsonix checks, if the value has the same type as declared in the property or element declaration. If these types differ, Jsonix will add an `xsi:type` attribute specifying the actual type of the value.

# Turning xsi:type support off

`xsi:type` support is turned on by default. You can turn `xsi:type` support off using the `supportXsiType : false` option:

```javascript
var context = new Jsonix.Context([GH70], { supportXsiType : false });
```