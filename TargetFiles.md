## Target files

The target files eligible for bumped versions include the following.

1. The dotnet SDK style `.csproj` file, an XML based strategic element replacement of the versions.
    * i.e. `<Version>1.2.3.4</Version>`.
1. `AssemblyInfo.cs` based _version assembly attributes_.
    * i.e. `[assembly: AssemblyVersion("1.2.3.4")]`

### Candidate specifications

1. The custom task includes your `.csproj` file by default.
1. Additionally, the default set of included files also includes the `AssemblyInfo.cs` file when such a one exists.

Consumers get both of these _"for free"_ as it were, out of the box, since they are the most common use case pattern. The consumer may specify additional such assets to include; all paths are relative to that of the project file.

```xml
<ItemGroup>
    <FilesToBump Condition="Exists('Properties\AssemblyInfo.cs')" Include="Properties\AssemblyInfo.cs" />
</ItemGroup>
```

### Specifying additional files to bump

Specifying additional files to bump is the simplest of use cases to consider. Remember, `AssemblyInfo` is not the only place where additional such [*Assembly attributes may be set in code*](https://learn.microsoft.com/en-us/dotnet/standard/assembly/set-attributes), via the `FilesToBump` property item, i.e.

```xml
<ItemGroup>
    <FilesToBump Include="Properties\AdditionalAssemblyInfo.cs" />
</ItemGroup>
```

Note, these do not have to live in a `Properties` directory, nor do they have to be called `AdditionalAssemblyInfo.cs`. See also caveats <sup>\[[1](#msbuild-caveats)\]</sup> concerning mixing with different `MSBuild` conventions.

---
<sup>\[<a name="msbuild-caveats">1</a>\] With any of these inputs, usual `MSBuild` `Condition` guidance applies, so you may mix and match the specified files to bump depending on `Configuration`, `TargetFramework`, or other criteria, at your discretion.</sup>
