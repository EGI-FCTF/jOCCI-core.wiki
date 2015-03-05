This is an overview of **jOCCI-core** classes and their functionality within the library.

## Core

jOCCI's core classes are situated in `cz.cesnet.cloud.occi.core` package. It consists of all OCCI core classes: `Category`, `Kind`, `Mixin`, `Action`, `Entity`, `Resource`, `Link` and two additional classes `ActionInstance` (representing instance of OCCI action class) and `Attribute` (representing attribute of OCCI entities and its properties).

## Infrastructure

OCCI infrastructure classes can be found in `cz.cesnet.cloud.occi.infrastructure` package. Package contains classes: `Compute`, `IPNetwork`, `IPNetworkInterface`, `Network`, `NetworkInterface`, `Storage` and `StorageLink`. All the classes extends either `Resource` or `Link` class and comes with methods for accessing and modifying their specific attributes. All the attributes' values that can be represented as an enumeration, can be found in `cz.cesnet.cloud.occi.infrastructure.enumeration` package.

## Containers
OCCI entities can be grouped either in class `Model` or class `Collection`. `Model` represents OCCI model structure and can contain meta classes such as `Kind`, `Mixin` and `Action`. On the other hand, class `Collection` serves as a container for OCCI instances - `Link`, `Resource` and `ActionInstance`. An instance of `Model` class can be assigned to the `Collection` which means that all the entities in the collection have the same specified model.

## Parsing
All the OCCI classes have methods `toText()` and `toHeaders()` which allows them to render themselves into their text representation which can be further used for communication with a server.

In the opposite way, `Parser` interface and its implementation `TextParser` is used to parse OCCI entities from server responses. `TextParser` currently supports the following content types for OCCI-compliant messages:
* text/plain (HTTP body)
* text/occi (HTTP headers)
* text/uri-list (HTTP body, used for listings)