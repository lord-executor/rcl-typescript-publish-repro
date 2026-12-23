# Documented TypeScript integration for Razor class libraries fails with TypeScript 7

Minimal Razor class library that follows
[Typescript integration](https://learn.microsoft.com/aspnet/core/razor-pages/ui-class?view=aspnetcore-11.0&tabs=visual-studio#typescript-integration)
in the ASP.NET Core docs. The markup from the docs is in the second half of `RclTypeScriptRepro.csproj`.

## Steps

```
dotnet build
```

**Expected:** `Client/greeter.ts` is compiled to `wwwroot/greeter.js`, which is included in the static web assets.

**Actual:** The build fails:

```
Microsoft.Common.CurrentVersion.targets(1208,7): error MSB4057: The target "CompileTypeScriptWithTSConfig" does not exist in the project.
```

## Affected versions

The same project works with older package versions. Delete `bin`, `obj` and `wwwroot` between runs:

```
dotnet build -p:TypeScriptPackageVersion=6.0.3
```

| Microsoft.TypeScript.MSBuild | Build  | `greeter.js` in static web assets |
|------------------------------|--------|-----------------------------------|
| 5.9.3                        | OK     | Yes                               |
| 6.0.3                        | OK     | Yes                               |
| 7.0.0                        | Failed | -                                 |
| 7.0.1                        | Failed | -                                 |

Tested with .NET SDK 11.0.100 on Windows.

## Cause

None of the targets that the documentation refers to exist in the 7.x package: `CompileTypeScriptWithTSConfig`,
`GetTypeScriptOutputForPublishing` and `TypeScriptDeleteCompilerOutput`. It only defines `SetTscExecutable`,
`RunTscCompile` and `CleanTypeScriptOutputs`.

Calling `RunTscCompile` early isn't enough to replace them. The `Content` items have already been evaluated at that point,
so in a clean checkout the generated files also have to be added to `Content`.

## Workaround for 7.x

Replace the documented `PrepareForBuildDependsOn` property, `Content` item and
`RemoveDeletedTypeScriptOutputsFromContent` target with this:

```xml
<Target Name="IncludeTypeScriptOutputs"
        BeforeTargets="ResolveProjectStaticWebAssets"
        DependsOnTargets="SetTscExecutable;RunTscCompile">
  <ItemGroup>
    <_TypeScriptOutput Include="$([MSBuild]::MakeRelative('$(MSBuildProjectDirectory)', '%(TypeScriptGeneratedFiles.FullPath)'))"
                       Condition="'@(TypeScriptGeneratedFiles)' != ''" />
    <Content Include="@(_TypeScriptOutput)" Exclude="@(Content)" />
  </ItemGroup>
</Target>
```
