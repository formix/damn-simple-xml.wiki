Damn Simple XML
================
(test)[#test]
Damn Simple XML (DSX) is an XML serialization library meant to ease programmer's life. To use this module, install it using `npm install damn-simple-xml` and then do `require("damn-simple-xml")` to obtain the serializer constructor.

DSX library behavior is close to the behavior of the .NET serialization library. As of today, we already support a declarative way to specify attribute fields and array items. Moreover, there is currently a way to obtain interleaved text within a set of given node with the `_text` auto property. The next release shall support a fully declarative way to deserialize inline text like the `XmlTextAttribute` class does in .NET.

The version 0.6 includes many breaking changes compared to the version 0.5 of the library. We did that to get back in-line with actual NodeJS existing standards and to standardize the declaration of field's attributes and array items.

Just like in .NET serialization, a DSX serializer is declared for a particular type of object. Since Javascript is not typed and don't have attributes, we use the constructor to inform the serializer of what needs to be serialized as attribute and what are the name of an array item. See this example:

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
<a name="test"></a>
In the preceding example, the `serializer` constructor makes it tightly binded to the "organisation" structure and will probably fall back to the default behavior for a "product" object. DSX default behavior is to dump every object's fields as xml elements and any field named `_text` as inline text within the current xmls element. See the [general behavior](wiki/general-behavior) page for more information on the subject.





