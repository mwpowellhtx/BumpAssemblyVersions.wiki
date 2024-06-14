## Bump version specifications

[crawling]: <> (crawling relative paths does not quite work correctly we think)
[crawling]: <> (./ does not know its root should be 'wiki')
[crawling]: <> (furthermore ../ appears to crawl one too many levels)
After [_input files_](../wiki/TargetFiles) have been determined, then you must configure which versions to bump. We will enumerate more detailed options in a subsequent page, but here we are focused on the top most specification.

There are several known versions which may be bumped depending upon whether you are talking about the `Project XML` variety or the `Assembly Attribute` sort. These are enumerated as follows:

|Version kind|Description|
|---|---|
|`Version`|Usage with `.csproj` file format, i.e. `<Version/>`.|
|`FileVersion`|`.csproj` analogous to [`AssemblyFileVersionAttribute`](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.assemblyfileversionattribute).|
|`InformationalVersion`|`.csproj` analogous to [`AssemblyInformationalVersionAttribute`](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.assemblyinformationalversionattribute).|
|`PackageVersion`|Usage with the [`.csproj`](https://learn.microsoft.com/en-us/nuget/reference/msbuild-targets#pack-target-inputs) additions.|
|`AssemblyVersion`|Serves a dual purpose for both the `.csproj` file format, i.e. `<AssemblyVersion/>`, as well as for [`AssemblyVersionAttribute`](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.assemblyversionattribute), with [_additional guidance_](https://learn.microsoft.com/en-us/troubleshoot/developer/dotnet/framework/general/assembly-version-assembly-file-version#assemblyversion).|
|`AssemblyFileVersion`|For use with [`AssemblyFileVersionAttribute`](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.assemblyfileversionattribute), with [_additional guidance_](https://learn.microsoft.com/en-us/troubleshoot/developer/dotnet/framework/general/assembly-version-assembly-file-version#assemblyfileversion).|
|`AssemblyInformationalVersion`|For use with [`AssemblyInformationalVersionAttribute`](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.assemblyinformationalversionattribute), with [_additional guidance_](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/versioning#assembly-informational-version).|

And which may be specified as follows, for example:

```xml
<ItemGroup>
    <BumpVersionSpec Include="FileVersion" ... />
</ItemGroup>
```

See [caveats](#msbuild-caveats) concerning mixing with different `MSBuild` conventions. Also refer to Microsoft documentation <sup>\[[2](#dotnet-docs-issues-6476) [3](#microsoft-dotnet-generateassemblyinfo-targets)\]</sup> concerning the project file format, assembly attributes, etc. For now, this is the best guidance I can offer anyone doing the math and figuring on connecting which versions with which other versions.

---
<sup>\[<a name="msbuild-caveats">1</a>\] With any of these inputs, usual `MSBuild` `Condition` guidance applies, so you may mix and match the specified files to bump depending on `Configuration`, `TargetFramework`, or other criteria, at your discretion.</sup>

<sup>\[<a name="dotnet-docs-issues-6476">2</a>\] [Document AssemblyInfo properties](https://github.com/dotnet/docs/issues/6476)</sup>

<sup>\[<a name="microsoft-dotnet-generateassemblyinfo-targets">3</a>\] [https://github.com/dotnet/sdk/blob/master/src/Tasks/Microsoft.NET.Build.Tasks/targets/Microsoft.NET.GenerateAssemblyInfo.targets](https://github.com/dotnet/sdk/blob/master/src/Tasks/Microsoft.NET.Build.Tasks/targets/Microsoft.NET.GenerateAssemblyInfo.targets)</sup>