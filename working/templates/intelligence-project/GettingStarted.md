# Getting Started with a DataMiner Intelligence Project

This project is ready for you to add DataMiner Intelligence artifacts.

## Adding Intelligence artifacts

### Using Visual Studio

1. Right-click the correct folder node in Solution Explorer.
2. Select **Add** > **New Item**.
3. Select the appropriate DataMiner Intelligence template.
4. Enter the artifact name and select **Add**.

Select the destination folder for the artifact before opening **Add** > **New Item**:

- `Agents` for Agent files
- `AdHoc` for Data Source files
- `Dom` for DOM files
- `Scripts` for Script files
- `Skills` for Skill files

### Using the .NET CLI

Run the command from the directory that contains the restored project's `.csproj` file and pass the destination folder with `--output`. If the project context is ambiguous, specify the project with `--project`. For example, to create an Agent file:

```bash
cd path/to/your/intelligence-project
dotnet new dataminer-intelligence-agent-file --name my-agent --output Agents
```

Use the corresponding project folder for each template:

- `Agents`: `dataminer-intelligence-agent-file`
- `AdHoc`: `dataminer-intelligence-data-source-file`
- `Dom`: `dataminer-intelligence-dom-file`
- `Scripts`: `dataminer-intelligence-script-file`
- `Skills`: `dataminer-intelligence-skill-file`

## Schema version

The schema version selected when creating the project is stored in the `DefaultIntelligenceSchemaVersion` property in the `.csproj` file. New Intelligence files use this version unless you explicitly select another version when creating an item.

If that property is empty or unavailable, the Agent file template first tries to infer a compatible version from the project's minimum DataMiner and web versions. For example, use `10.7.1.0 - 17959` for DataMiner and `10.7.1 (CU0)` for web. If inference is not possible, it uses `2.0`, which may not be compatible with the project's minimum versions. The other item templates use `2.0` when the project property is empty or unavailable.

The project requires DataMiner 10.7.1 and DataMiner web 10.7.1 for schema 1.0 and 1.1, or web 10.7.2 for schema 1.2 and 2.0. If you change the default schema version later, update `MinimumRequiredDmVersion` and `MinimumRequiredDmWebVersion` as needed.

## Building and deploying

Build the project to validate the Intelligence artifacts.

If **Create DataMiner Package** was enabled when the project was created, the build also generates a DataMiner application package. The generated `.dmapp` file is available in the standard build output folder.

You can deploy the generated package to a DataMiner Agent using the normal DataMiner deployment workflow.

If **Create DataMiner Package** was disabled, the project still builds and validates the Intelligence artifacts, but it does not produce a deployable `.dmapp` file. Create a new project with **Create DataMiner Package** enabled when you need package generation.

For more information, visit [DataMiner Docs](https://docs.dataminer.services/).