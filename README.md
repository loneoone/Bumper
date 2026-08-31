# Bumper

Udemy Unity 6.18f1 game for learning.

## Editor setup (VS Code + .NET)

This matches the course’s Visual Studio Code and .NET SDK requirements.

1. Install [Visual Studio Code](https://code.visualstudio.com/).
2. Install the [.NET SDK](https://dotnet.microsoft.com/download) (SDK, not Runtime). Confirm with:

   ```bash
   dotnet --version
   ```

3. Open this folder in VS Code and install the recommended extensions when prompted:
   - Unity (`visualstudiotoolsforunity.vstuc`)
   - C# Dev Kit (`ms-dotnettools.csdevkit`)
   - C# (`ms-dotnettools.csharp`)
   - IntelliCode for C# Dev Kit (`ms-dotnettools.vscodeintellicode-csharp`)

Workspace settings in `.vscode/settings.json` turn on auto-save, format-on-save, and the C# formatter. After Unity generates the project, set **Edit → Preferences → External Tools → External Script Editor** to Visual Studio Code, and keep the **Visual Studio Editor** package at 2.0.20 or newer.
