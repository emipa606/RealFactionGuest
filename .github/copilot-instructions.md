# GitHub Copilot Instructions for Real Faction Guest (Continued)

## Mod Overview and Purpose

**Real Faction Guest (Continued)** is an update of the YAYO mod that solves the issue of event and quest pawns being forcibly changed to vanilla pawns, even when they belong to mod factions. This mod ensures that real faction pawns added as mods can be encountered in various situations within the game of RimWorld.

## Key Features and Systems

### Features
- **Event and Quest Pawn Compatibility:** Ensures that pawns from mod factions, including human and non-human factions, vanilla expanded factions, human alien races, and garam races, remain as their original faction types during events and quests.
- **Saved Game Compatibility:** Works with saved games, affecting only new events or quests.
- **Incompatible with Empire Mod:** Users should be aware that this mod is not compatible with the Empire mod.

### Systems
- **Harmony Patching:** Utilizes Harmony to modify the behavior of the game's code.
- **XML Integration:** Uses XML definitions to configure work givers and other game systems.
- **C# Code:** Includes custom C# code to handle pawn generation and other game logic.

## Coding Patterns and Conventions

### C# Conventions
- **File Structure:** C# files are organized into logical directories based on functionality (e.g., `raceQuestPawn` for pawn generation-related code).
- **Class and Method Naming:** Use PascalCase for class names and camelCase for method names.
- **Comments and Documentation:** Include comments and XML documentation to explain complex logic and usage.
- **Error Handling:** Implement error handling and logging for debugging and maintaining the mod.

### XML Conventions
- **Def Structure:** XML files define game entities such as work givers and scanners using the `Def` structure.
- **Versioning:** Ensure that XML files are compatible with the version of RimWorld being used.
- **Namespace and Prefix:** Use appropriate XML namespaces and prefixes to avoid conflicts and ensure clarity.

## XML Integration

### Key XML Files
- **About.xml:** Contains metadata about the mod, including dependencies.
- **WorkGivers.xml:** Defines work givers used by the mod.

### XML Example
xml
<Defs>
  <WorkGiverDef>
    <defName>ScannerDef</defName>
    <modExtensions>
      <ScannerDefModExtension>
        <scannerType>Human</scannerType>
      </ScannerDefModExtension>
    </modExtensions>
  </WorkGiverDef>
</Defs>


## Harmony Patching

### Key Harmony Patches
- **PawnGenerator_GeneratePawn.cs:** Uses Harmony to prefix the `GeneratePawn` method to ensure pawns retain their faction types during generation.

### Harmony Example
csharp
using HarmonyLib;
using RimWorld;
using Verse;

namespace RealFactionGuest
{
    public class PawnGenerator_GeneratePawn
    {
        [HarmonyPrefix]
        public static bool Prefix(PawnGenerationRequest request, out Pawn __result)
        {
            // Custom logic to ensure pawns retain faction types
            // ...

            return true; // Return true to continue with the original method
        }
    }
}


## Suggestions for Copilot

1. **Mod Compatibility:** Ensure that any changes do not introduce compatibility issues with other mods, especially the Empire mod.
2. **Error Handling:** Add error handling and logging to help with debugging and maintaining the mod.
3. **Documentation:** Update comments and XML documentation to reflect any changes made.
4. **Testing:** Thoroughly test any changes with various scenarios to ensure they work as intended.
5. **Community Engagement:** Share any improvements or variations with the community through the Discord channel for collaboration.

By following these guidelines, contributors can effectively use GitHub Copilot to enhance and maintain the **Real Faction Guest (Continued)** mod.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Temporary files

- Do not create temporary files, build output, test artifacts, or Copilot session
  folders inside the mod root.
- Store temporary artifacts under `%USERPROFILE%\CopilotTemp\[modname]`.
- Direct build and test output there as well, without changing project settings.
- Clean up task-specific temporary artifacts when finished.

## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

