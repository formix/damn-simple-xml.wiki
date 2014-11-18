### [0.6.0 (2014-11-10)](https://github.com/formix/damn-simple-xml/issues?q=milestone%3A%22Deserialization+support+all+XML+tags+%28version+0.6%29%22)
* **Serialization**
* Changed License to MIT
* _text fields are now deserialized by trimming and then concatenating the string content with a space
* Code simplification (usage of a default behavior object)
* Updated documentation
* Serialization of _text fields
* **Breaking change**: *deserialize* callback to `function(err, pair)`
* **Breaking change**: modified the way arrays are specified
* Added a way to specify attributes in the behavior object


### 0.5.7 (2014-10-14)
* Added support for node-text-node and text-node-text sequences in XML.

### 0.5.6 (2014-10-11)
* Updated documentation

### 0.5.5 (2014-10-07)
* Added support to nodes having attribute and text
* Updated tests

### 0.5.4 (2014-09-06)
* Added array name declaration
* Added unit tests
* Added documentation

### 0.5.3 (2014-09-03)
* Added unit tests
* Updated documentation

### 0.5.2 (2014-09-03)
* Added unit tests with mocha
* Corrected an issue with array deserialization of native types

### 0.5.1 (2014-08-31)
* Updated documentation

### 0.5.0 (2014-08-31)
* First deployment, basic XML deserialization
* Initial documentation