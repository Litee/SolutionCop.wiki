### What this rule is about?

TODO

### Why should I enable this rule?

TODO

### How to enable/configure this rule

```xml
<Rules>
...
<FilesIncludedIntoProject enabled="true">
  <FileName>*.cs</FileName>
  <Exception>
    <Project>ProjectToExcludeFromCheck.csproj</Project>
  </Exception>
  <Exception>
    <Project>ProjectWithSpecificException.csproj</Project>
    <FileName>ProjectSpecificException*.cs</FileName>
  </Exception>
  <Exception>
    <FileName>*.global.exception.pattern.cs</FileName>
  </Exception>
</FilesIncludedIntoProject>
...
</Rules>
```