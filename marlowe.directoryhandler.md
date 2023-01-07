# DirectoryHandler

Namespace: Marlowe

A directory handler that discovers C# files in a given directory. It's only current use is the [DirectoryHandler.GatherFileInformation(String, Boolean)](./marlowe.directoryhandler.md#gatherfileinformationstring-boolean) function.

```csharp
public static class DirectoryHandler
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [DirectoryHandler](./marlowe.directoryhandler.md)

## Methods

### **GatherFileInformation(String, Boolean)**

Searches a given directory for C# files and returns a list of absolute directories to these files.
 It is predominately used in this application by the [Interpeter](./marlowe.interpeter.md).

```csharp
public static List<string> GatherFileInformation(string path, bool checkSubDirectories)
```

#### Parameters

`path` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Directory to files to be read.

`checkSubDirectories` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Toggleable sub directory search

#### Returns

[List&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)<br>
A list of directories for C# files.
