ProLeak is the framework that enables you to easily create mods for Legion TD 2!

Ignore the technical part of modding and focus on bringing your ideas to life.

## Prerequisite
This guide will assume you know the basis of C# and that you have an IDE like Visual Studio or Rider.

## The blank mode
The blank mode is the easiest way to get coding, no setup necessary!\
You simply download the .zip, extract it somewhere, and open the file Mod.csproj with your IDE.

## Your project folder
- The file `Mod.csproj` describe your mod. You are free to edit it, but you should not have to edit something else than `AssemblyName`, `Description`, `Version`, `PackageId`, `Title`, `Authors`, and the filename.\
`PackageId` is not tied to a particular format, but you must make sure it is unique and will not change later in your project. So follow the model of the one you are given and you'll be good.
- `NuGet.Config` allows you to use ProLeak so don't edit it
- The folder `.run/` contains the script to use to compile and try your mod! Add them to your IDE or just type `dotnet build` in your project folder to compile.
- The file `Mod.cs` contains the code of your mod, we'll come back to this later