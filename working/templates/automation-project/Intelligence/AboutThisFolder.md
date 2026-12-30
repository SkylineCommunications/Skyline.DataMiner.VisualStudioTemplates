# Intelligence

Store DataMiner Intelligence script tool definitions for this Automation script in this folder.

Create a new script tool with the `dataminer-intelligence-script-file` template. Set its script name to the name of the Automation script.

The project records the selected schema version in its `DefaultIntelligenceSchemaVersion` property. New Intelligence files use that version unless you explicitly select another version when creating an item.

If that property is empty or unavailable, the item templates try to infer a compatible version from the project's minimum DataMiner and web versions. If inference is not possible, they use `2.0`, which may not be compatible with the project's minimum versions.

Schema 1.1 requires DataMiner 10.7.1 and web 10.7.1; schema 1.2 and 2.0 require DataMiner 10.7.1 and web 10.7.2. If you change the default schema version later, update the project's `MinimumRequiredDmVersion` and `MinimumRequiredDmWebVersion` as needed.

## Visual Studio

Right-click this folder in Solution Explorer, select **Add** > **New Item**, choose the DataMiner Intelligence Script File template, and select **Add**.

## .NET CLI

Run this command from the directory containing the project `.csproj` file:

```bash
dotnet new dataminer-intelligence-script-file --name my-script --output Intelligence
```
