# Intelligence

Store DataMiner Intelligence script tool definitions for this Automation script in this folder.

Create a new script tool with the `dataminer-intelligence-script-file` template. Set its script name to the name of the Automation script.

The project records schema version `1.1` in its `DefaultIntelligenceSchemaVersion` property. The script file template defaults to `1.1`; you can select another supported version when adding an item.

If you use a different schema version, review the project's `MinimumRequiredDmVersion` and `MinimumRequiredDmWebVersion` as needed.

## Visual Studio

Right-click this folder in Solution Explorer, select **Add** > **New Item**, choose the DataMiner Intelligence Script File template, and select **Add**.

## .NET CLI

Run this command from the directory containing the project `.csproj` file:

```bash
dotnet new dataminer-intelligence-script-file --name my-script --output Intelligence
```
