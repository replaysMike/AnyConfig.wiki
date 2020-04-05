One of the key features of AnyConfig is the ability to load the same configuration on either .Net Core or .Net Framework projects. You can have a single configuration class serialized from either JSON or XML configuration without any additional work needed.

Here's a full example that illustrates configuration:

```csharp
[LegacyConfigurationName(prependChildrenName: "TestConfiguration")]
public class TestConfiguration
{
  public bool BoolSetting { get; set; }
  public string StringSetting { get; set; }
  public CustomEnum CustomEnumSetting { get; set; }

  [LegacyConfigurationName(childrenMapped: true)]
  public TestConfigurationObject TestConfigurationObject { get; set; }
}
public class TestConfigurationObject
{
  public string Name { get; set; }
  public string Value { get; set; }
}
```

```json
{
  "TestConfiguration": {
    "BoolSetting": true,
    "StringSetting": "Test",
    "CustomEnumSetting": "Second",
    "TestConfigurationObject": {
      "Name": "TestName",
      "Value": "TestValue"
    }
  }
}
```

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <appSettings>
    <add key="" value="" />
    <add key="" value="" />
    <add key="" value="" />
    <add key="" value="" />
    <add key="" value="" />
  </appSettings>
</configuration>
```