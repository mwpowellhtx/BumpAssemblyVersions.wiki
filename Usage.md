## Usage

1. Add the [`BumpAssemblyVersions`](https://github.com/mwpowellhtx/BumpAssemblyVersions) NuGet package reference to your project.
1. Optionally, you may edit your `.csproj` file with the appropriate assembly version instructions.

Caution: You may need to indicate `PrivateAssets="All"` to the `PackageReference` declaration in order to avoid carrying the `BumpAssemblyVersions` dependency with your project into unit testing and deployment phases.

Tested using [`NuGet 6.10+`](https://dist.nuget.org/win-x86-commandline/latest/nuget.exe), at the time of this documentation. This also assumes protocols involving [project `build` and `buildMultiTargeting` assets](https://learn.microsoft.com/en-us/nuget/concepts/msbuild-props-and-targets), in particular, which was a primary motivating issue driving the [latest release](https://github.com/mwpowellhtx/BumpAssemblyVersions/releases/v1.9.0).

All versions are bumped just prior to the `MSBuild` `Build` step, before either `BeforeBuild` for _single targeted_ projects, or `DispatchToInnerBuilds` for _multi targeted_ projects.

We handle the internal target management for you. All you need to do is declare your specifications, strategies, etc.
