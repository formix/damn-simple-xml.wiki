Damn Simple XML
================
Damn Simple XML (DSX) is an XML serialization library meant to ease programmer's life. To use this module, install it using `npm install damn-simple-xml` and then do `require("damn-simple-xml")` to obtain the serializer's constructor.

DSX behavior is similar to that of .NET serialization. As of today, we already support a declarative way to specify attribute fields and array items. Moreover, there is currently a way to obtain interleaved text within a set of given node with the `_text` auto property. The next release shall support a fully declarative way to deserialize inline text like the `XmlTextAttribute` class does in .NET.

The version 0.6 includes many breaking changes compared to the version 0.5 of the library. We did that to get back in-line with actual NodeJS existing standards and to ease declaration of field attributes and array items. We are truly sorry for impacts on your project but since this is my first node open source project, I wanted to get inline with most obvious generally accepted standards like (err, callback) asynchronous function calls as soon as possible.

Just like in .NET serialization, a DSX serializer is declared for a particular type of object. Since Javascript is not typed and don't have [attribute](http://stackoverflow.com/questions/20346/net-what-are-attributes) / [annotation](http://docs.oracle.com/javase/1.5.0/docs/guide/language/annotations.html) mechanism, we use the constructor to inform the serializer of what needs to be serialized as attribute and what are the name of arrays and array items. See this example:

```javascript
var Serializer = require("damn-simple-xml");
var serializer = new Serializer(
    arrays: {
        "organisation.employees": "employee"
    },
    attributes: {
        "organisation.employees.employee": ["id", "number"]
    }
);
```

In the preceding example, the `serializer` constructor makes it tightly binded to the "organisation" structure and will fall back to the default behavior for a "product" object. Note that behavior declaration must be fully qualified, which means that the targeted field have to be named from the XML root stand point up to the field.

DSX default behavior is to dump every object's fields as XML elements and any field named `_text` as inline text within the current XML element.

## Table of content
* [serializer](#serializer)
  * [constructor(behavior)](#constructor)
  * [serializer.behavior](#serializer_behavior)
  * [serializer.serialize(root, callback)](#serializer_serialize)
  * [serializer.deserialize(xml, callback)](#serializer_deserialize)

# <a name="serializer"></a> serializer

## <a name="constructor"></a> constructor(behavior)
The constructor creates a serializer instance using the optional `behavior` object. The `behavior` supports two fields:

### arrays
The **arrays** field is a map relating array element name and their child items. The key value must be the complete path to the corresponding field name, including all parents up to the XML root element name separated by dots(.). The value part is the name of the array item. 

*A `behavior` object example with two defined array fields:* 
```javascript
var Serializer = require("damn-simple-xml");
var serializer = new Serializer({
  arrays: {
    "organization.employees": "employee",
    "organization.customers": "customer"
  }
});
```

**Explanations** 

When _deserializing_ XML, when encountering the `employees` element inside the root name `organisation`, a JavaScript array will be created. When _serializing_, each childs of the `employees` will be serialized inside an `employee` element. The same goes for `customers`.

### attributes


See   [serializer.serialize(root, callback)](#serializer_serialize) and [serializer.deserialize(xml, callback)](#serializer_deserialize) for specific examples.

## <a name="serializer_behavior"></a> serializer.behavior

## <a name="serializer_serialize"></a> serializer.serialize()

## <a name="serializer_deserialize"></a> serializer.deserialize()


