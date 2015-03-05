**jOCCI-core** is a java-based implementation of the [OCCI (Open Cloud Computing Interface) standard](http://occi-wg.org/about/specification/). **jOCCI-core** currently implements:

* classes defined by the OCCI Core model and methods for manipulating them
* methods for rendering plain-text or HTTP header representations of those classes' instances
* methods for basic parsing of such renderings
* methods for validation of OCCI requests with respect to known models on client-side

**jOCCI-core** is a base component of [jOCCI-api](https://github.com/EGI-FCTF/jOCCI-api) library that implements transport functions for rendered OCCI queries.