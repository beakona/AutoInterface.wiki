AutoInterface is a .NET Standard 2.0 library that runs during compile-time.

Inside your .NET project:
1. Install NuGet package `BeaKona.AutoInterfaceGenerator` or add `BeaKona.AutoInterfaceGenerator.dll` as Analyzer to your Visual Studio `.csproj` file.
```xml
<ItemGroup>
   <Analyzer Include="absolute-or-relative-path-to\BeaKona.AutoInterfaceGenerator.dll"/>
</ItemGroup>
```
2. Mark class as `partial`.
3. Explicitly enlist target interface in class interface list [NOTE: this is a design decision, not technical restriction].
4. Append attribute `BeaKona.AutoInterfaceAttribute` to a backing member which will handle calls.

---

### Additional links

[Introducing C# source generators](https://devblogs.microsoft.com/dotnet/introducing-c-source-generators/)  
[Source Generators Cookbook](https://github.com/dotnet/roslyn/blob/master/docs/features/source-generators.cookbook.md)
