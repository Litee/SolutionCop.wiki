### What?

Fails if there are references to *nuget.targets* from any *.csproj* file except those that are specified as exceptions.

### Why?

For more details why this approach is not recommended anymore please look here: https://docs.nuget.org/Consume/Package-Restore/Migrating-to-Automatic-Package-Restore

### Sample configuration:

    <NuGetAutomaticPackagesRestore enabled="true">
      <Exception><Project>Project.csproj</Project></Exception>
      <Exception><Project>Another.Project.csproj</Project></Exception>
    </NuGetAutomaticPackagesRestore>