## What?

Checks that all packages specified in packages.config are referenced in corresponding *.csproj* file. Exceptions can include one or more package name (useful for tool packages that have no binaries to reference) or one or more project name or both (AND logic will be applied).

## Why?

Consistency

## Example config section

    <NuGetPackagesUsage>
      <Exception>
        <Project>MyProject.csproj</Project>
        <Package>package-id</Package>
      </Exception>
      <Exception>
        <Package>package-id</Package>
      </Exception>
      <Exception>
        <Package>another-package-id</Package>
      </Exception>
    </NuGetPackagesUsage>