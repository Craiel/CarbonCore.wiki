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

### Examples

[EnumValues.tt](https://github.com/Craiel/CarbonCore/blob/master/Source/ContentServices/Logic/Enums/EnumValues.tt)<br/>
[EnumValues.cs](https://github.com/Craiel/CarbonCore/blob/master/Source/ContentServices/Logic/Enums/EnumValues.cs)

## Xaml Resource Uri's and Dictionaries

### Classes
`ResourceGeneration` - adds support to auto genarate Resource Dictionaries and Uri's from embedded resources in the project

### Usage
The general use of the class is the same for either a static resource class or a xaml dictionary:

* Initialize:  `ResourceGeneration.Initialize(this.Host, Host.TemplateFile);`
* Locate Resources: `ResourceGeneration.LocateResources();`
* Write out results: `ResourceGeneration.UriResult` or `ResourceGeneration.XamlResult`

### Examples

[Static.Resources.tt](https://github.com/Craiel/CarbonCore/blob/master/Source/Resources/Static.Resources.tt) - Xaml Resource Dictionary<br/>
[Static.tt](https://github.com/Craiel/CarbonCore/blob/master/Source/Resources/Static.tt) - Static Uri class

# References
* [Code Generation and T4 Text Templates](https://msdn.microsoft.com/en-us/library/bb126445.aspx)