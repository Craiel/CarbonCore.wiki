## Tags
* **Type: [[Library|Index_ByType]]**
* **Namespace: [[CarbonCore.CodeGeneration|Index_ByNamespace]]**

# Overview
CarbonCore contains a project to deal with Generation of internal code by use of Visual Studio T4 Templates.

### Classes
`CodeGenerationUtils` - responsible for setting up the Service Provider and DTE

# Implementations
## Static Enum Lists
This avoids multiple calls to the reflection function Enum.GetValues() at runtime.

### Classes
`EnumValueGeneration` - adds support for auto generated EnumValue classes containing static readonly lists with the values of enums. 

This is an example of a EnumValues.tt script which will collect all Enum classes in the same directory and build the static lists into EnumValues.cs:

[EnumValues.tt](https://github.com/Craiel/CarbonCore/blob/master/Source/ContentServices/Logic/Enums/EnumValues.tt)<br/>
[EnumValues.cs](https://github.com/Craiel/CarbonCore/blob/master/Source/ContentServices/Logic/Enums/EnumValues.cs)

## Xaml Resource Uri's and Dictionaries

## References
* [Code Generation and T4 Text Templates](https://msdn.microsoft.com/en-us/library/bb126445.aspx)