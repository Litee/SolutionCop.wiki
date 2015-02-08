### What this rule is about?

TODO

### Why should I enable this rule?

TODO

### How to enable/configure this rule

```xml
<Rules>
...
<TreatWarningsAsErrors enabled="false">
  <AllWarnings />
  <!--You may also define specific warnings-->
  <!--<Warning>0123</Warning>-->
  <!--<Warning>0124</Warning>-->
  <Exception>
    <Project>ProjectToExcludeFromCheck.csproj</Project>
  </Exception>
  <Exception>
    <Project>ProjectIsAllowedNotToTreatSomeWarningsAsErrors.csproj</Project>
    <Warning>0125</Warning>
  </Exception>
</TreatWarningsAsErrors>
...
</Rules>
```