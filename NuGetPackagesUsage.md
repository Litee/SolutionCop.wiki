## NuGetPackagesUsage

### What this rule is about?

Checks that all packages specified in packages.config are referenced in corresponding *.csproj* file. Exceptions can include one or more package name (useful for tool packages that have no binaries to reference) or one or more project name or both (AND logic will be applied).

### Why should I enable this rule?

Consistency, clean code base.

### How to enable this rule

    <Rules>
      ...
      <NuGetPackagesUsage>
        <Exception>
          <Project>ProjectIsAllowedToUseSpecificPackage.csproj</Project>
          <Package>package-id</Package>
        </Exception>
        <Exception>
          <Package>tool-package-id</Package>
        </Exception>
        <Exception>
          <Package>another-tool-package-id</Package>
        </Exception>
      </NuGetPackagesUsage>
      ...
    </Rules>
