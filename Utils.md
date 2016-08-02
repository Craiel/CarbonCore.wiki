## Tags
* **Type: [[Library|Index_ByType]]**
* **Namespace: [[CarbonCore.Utils|Index_ByNamespace]]**

# Overview
CarbonCore.Utils contains the most compatible set of utility functions and helpers.
It is compatible with .net 3.5 and up including unity.

There are several subsets of util libraries:
* [Utils.Edge](https://github.com/Craiel/CarbonCore/wiki/Utils-Edge)
* [Utils.Edge.CommandLine](https://github.com/Craiel/CarbonCore/wiki/Utils-Edge-CommandLine)
* [Utils.Edge.DirectX](https://github.com/Craiel/CarbonCore/wiki/Utils-Edge-DirectX)
* [Utils.Edge.WPF](https://github.com/Craiel/CarbonCore/wiki/Utils-Edge-WPF)
* [Utils.Lua](https://github.com/Craiel/CarbonCore/wiki/Utils-Lua)

# Collections

## Circular Buffer

### Classes

`CircularBuffer<T>`

### Description / Notes

This is a simple circular buffer implementation by wrapping an array with common collection accessors.
This collection is not thread-safe but access is very fast. There are several unit tests testing its functionality.

### Example

`var buffer = new CircularBuffer<int>(3);`<br/>
`buffer.Set(0, 0);`<br/>
`buffer.Add(101);`<br/>
`buffer.Get(0);`<br/>
`buffer.Get(100);`

## Extended Dictionary

### Classes

`ExtendedDictionary<T, TN>`<br/>
`IExtendedDictionary<T, TN>`

### Description

This is a dictionary implementation offering several extra features over the default collection
* Reverse dictionary lookup (Turn on with `EnableReverseLookup`, off by default to save memory and computing)
* AddRange() functions

## Default Value Extended Dictionary

### Classes

`DefaultValueExtendedDictionary<T, TN>`

### Description

This is a subset of Extended Dictionary that will always return a value in the form of the default <T> by adding the key to the collection. This type of collection is useful for filling up the key / value pairs and removing the need to check for existence before querying the list since entries will be added through any `list[T]` access.

# References
