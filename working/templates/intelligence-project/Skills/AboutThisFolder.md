# Skills

Store reusable DataMiner Intelligence skill instructions in this folder.

Create a new skill with the `dataminer-intelligence-skill-file` template. Skills contain focused instructions that can be reused by Intelligence agents.

Each skill has its own folder containing a `SKILL.md` file:

```text
Skills/
└── my-skill/
    ├── SKILL.md
    ├── additional-context.md
    └── references/
        └── my-template-1.md
```

- The `name` in `SKILL.md` must match the folder name: lowercase letters, digits and single hyphens, no leading or trailing hyphen, at most 64 characters. The template derives both from the name you enter.
- The `description` (at most 1,024 characters) decides when the skill is used, so write it as a trigger condition, for example "Use whenever ...".
- Optional resource files must be text-based (for example Markdown, templates or scripts) and must be inside the skill's own folder, directly or in a subfolder. Resources are not discovered automatically: reference each one in `SKILL.md` by its path relative to the skill folder, for example `references/my-template.md`.

## Visual Studio

Right-click this folder in Solution Explorer, select **Add** > **New Item**, choose the DataMiner Intelligence Skill File template, and select **Add**.

## .NET CLI

Run this command from the directory containing the project `.csproj` file:

```bash
dotnet new dataminer-intelligence-skill-file --name my-skill --output Skills
```
