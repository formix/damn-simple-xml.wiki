Damn Simple XML
================
Damn Simple XML is an XML serialization library meant to ease our programmer life. To use this module, install it using `npm install damn-simple-xml` and then do `require("damn-simple-xml")` to obtain the serializer constructor.

The library behavior is close to the behavior of the .NET serialization library. As of today, we already support a declarative way to specify attribute fields and array items. Moreover, there is currently a way to obtain interleaved text within a set of given node with the `_text` auto property. The next release shall support a fully declarative way of deserialize inline text like the `XmlTextAttribute` class does in .NET.

The version 0.6 includes many breaking changes compared to the version 0.5 of the library. We did that to get back in-line with actual NodeJS existing standards and to uniformize the declaration of field's attributes and array items.

