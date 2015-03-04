### What this rule is about?

TODO

### Why should I enable this rule?

TODO

### How to enable/configure this rule

```xml
<Rules>
...
<SameNameForAssemblyAndRootNamespace enabled="true">
  <Exception>
    <Project>ProjectToExcludeFromCheck.csproj</Project>
  </Exception>
</SameNameForAssemblyAndRootNamespace>
...
</Rules>
```