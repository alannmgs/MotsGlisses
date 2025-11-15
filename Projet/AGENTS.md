# Repository Guidelines

## Project Structure & Module Organization
The repository is a single .NET 8 console app anchored by `Projet.csproj` and the top-level entry point in `Program.cs`. Build artifacts land in `bin/` and intermediate files in `obj/`; both are auto-generated and should stay untracked. Place new domain classes in additional `.cs` files alongside `Program.cs`, and keep any assets (word lists, dictionaries, etc.) under a dedicated subfolder so they can be referenced via relative paths from the project root.

## Build, Test, and Development Commands
Run every command from the repository root unless a different path is noted.
- `dotnet restore` – resolve NuGet dependencies before first use or after editing the project file.
- `dotnet build -c Release` – compile and validate the code without executing it.
- `dotnet run --project Projet.csproj -- <args>` – execute the game locally; pass runtime arguments after the `--` separator.
- `dotnet publish -c Release -o publish` – create a self-contained drop in `publish/` for distribution.

## Coding Style & Naming Conventions
Follow the default C# conventions: 4-space indentation, Allman braces, and PascalCase for public types/members with camelCase locals. Nullable reference types and implicit usings are enabled in `Projet.csproj`, so annotate APIs explicitly (e.g., `string? input`). Keep top-level statements in `Program.cs` minimal; move complex logic into static classes or records with descriptive names such as `GridBuilder` or `ClueParser`. Run `dotnet format` before submitting to ensure consistent styling.

## Testing Guidelines
There is no test project yet; create one per feature area under `tests/` (e.g., `dotnet new mstest -n Projet.Tests -o tests/Projet.Tests`). Name test classes after the unit under test and methods with the pattern `Method_Scenario_Result`. Execute all suites with `dotnet test` and include representative sample boards or fixtures alongside the tests. Every new behavior should ship with at least one positive and one edge-case test so regressions are caught early.

## Commit & Pull Request Guidelines
Existing history uses short, capitalized summaries (see `Initial commit`), so keep subject lines imperative and under ~72 characters. Provide a concise body describing why the change is needed plus any follow-up actions. Pull requests should list the commands run (`dotnet build`, `dotnet test`, etc.), link related issues, and attach console output or screenshots when UI-facing features change. Request a reviewer before merging and wait for green CI (when available).
