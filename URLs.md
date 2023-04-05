This describes a URL scheme to reference hierarchical / chunked storage containers (hdf5, n5, and zarr),
their groups / datasets, and attributes.

## Basics

The URL consists of three parts, the `container`, the `group`, and the `attribute`:

```
container?group#attribute
```

Where the `container` specifies a path to the root of the container (usually file system or cloud storage), the `group` specifies a path to the group, relative to the container root, and the `attribute` specifies the path to an attribute relative to the group.

### Syntax

The URL syntax is based on [w3c's syntax for URI's](https://datatracker.ietf.org/doc/html/rfc3986#section-3), outlined by the diagram below.

A URL is formatted as:
* `container?group#attribute`

Which was chosen to align closely to general URIs, which are formatted as:
* `scheme://userinfo@host:port/path?query#fragment`
  * where the `userinfo@host:port` is called the `authority`
  * Having an authority is supported, but all current use cases have no authority


Our URL is such that
* the `container` is the `scheme`, `authority`, and `path` of the URI
* the `group` is the `query` of the URI
* the `attribute` is the `fragment` of the URI

For example: 

```
URL:                              container                                group        attribute
          ____________________________|_____________________________   _______|______   ____|____
         /                                                          \ /              \ /         \
         s3://janelia-cosem-datasets/jrc_mus-kidney/jrc_mus-kidney.n5?/em/fibsem-uint8#multiscales
         \_/  \_____________________________________________________/ \______________/  \________/
          |                           |                                       |             |
URI:   scheme                        path                                   query       fragment
```

#### general URI flow diagram

![URI flow diagram](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d6/URI_syntax_diagram.svg/1920px-URI_syntax_diagram.svg.png)


### Attribute paths

When using the N5-API, metadata attributes are generally refered to by a string valued name or "key".
For example, the version of an n5 container is stored at the key `"n5"`:

```json
{ "n5" : "2.6.1" }
```

> **Note**
> We will visualize attributes using JSON here, but the same principles will work for backends that do not store attributes with JSON (e.g. HDF5).

Attributes can be written to a container using `N5Writer`'s `setAttribute( String group, String key, Object value)` method and
read using `N5Reader`'s `getAttribute( String group, String key, Class class)` method.

```java
n5.setAttribute("group", "six", 6);
n5.getAttribute("group", "six", int.class); // returns 6
```

<details>

<summary>the result</summary>

```json
{ "six" : 6 }
```

</details>

where the examples here assume a variable `n5` exists of type `N5Writer`. Keys may be long and contain whitespace:

```java
n5.setAttribute("group", "The Answer to the Ultimate Question of Life, The Universe, and Everything", 42);
n5.getAttribute("group", "The Answer to the Ultimate Question of Life, The Universe, and Everything", int.class); // returns 42
```

The value of a given attribute can be a more complex type, such an array.

```java
n5.setAttribute(group, "array", new double[]{ 5, 6, 7, 8 });
n5.getAttribute(group, "array", double[].class))); // returns [5.0, 6.0, 7.0, 8.0]
```

Individual elements of the array can be retrieved by adding `[i]` after the key, where `i` is an integer (zero-based indexing).
N5 will return `null` for indexes outside the bounds of the array, including for negative values.

```java
n5.getAttribute(group, "array[0]", double.class); // returns 5.0
n5.getAttribute(group, "array[2]", double.class); // returns 7.0
n5.getAttribute(group, "array[9]", double.class); // returns null
n5.getAttribute(group, "array[-1]", double.class); // returns null
```

This notation may be used to set array values as well. Arrays will grow in size if they 
are too small to fit the requested (positive) index. Numeric arrays will be filled with zero.
Non-numeric arrays will be filled with null. Setting the value at a negative array index does nothing. 

```java
n5.setAttribute(group, "array[1]", 0.6);    // array is now [ 5.0, 0.6, 7.0, 8.0 ]
n5.setAttribute(group, "array[6]", 99.99);  // array is now [ 5.0, 0.6, 7.0, 8.0, 0.0, 0.0, 99.99 ]
n5.setAttribute(group, "array[-5]", -5);    // array is now [ 5.0, 0.6, 7.0, 8.0, 0.0, 0.0, 99.99 ]
```

