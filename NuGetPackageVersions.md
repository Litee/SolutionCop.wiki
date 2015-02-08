### What this rule is about?

This verification fails if version of NuGet package doesn't match specified criteria.

### Why should I enable this rule?

Control and consistency.

### How to enable/configure this rule

    <Rules>
      ...
      <NuGetPackageVersions>
        <Package id="first-package-id" version="1.0" />
        <Package id="second-project-id" version="2.0.3" />
        <Package id="third-package-id" version="[1.5.0, 2.0.0)" />
      </NuGetPackageVersions>
      ...
    </Rules>

More details about version ranges can be found here: http://docs.nuget.org/create/versioning#Specifying-Version-Ranges-in-.nuspec-Files