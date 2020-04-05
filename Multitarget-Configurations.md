One of the key features of AnyConfig is the ability to load the same configuration on either .Net Core or .Net Framework projects. You can have a single configuration class serialized from either JSON or XML configuration without any additional work needed.

Here's a full example that illustrates configuration:

```csharp
[LegacyConfigurationName(prependChildrenName: "TestConfiguration")]
public class TestConfiguration
{
  public bool BoolSetting { get; set; }
  public string StringSetting { get; set; }
  public CustomEnum CustomEnumSetting { get; set; }

  [LegacyConfigurationName(prependChildrenName: "SubConfig", childrenMapped: true)]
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
    <add key="TestConfigurationBoolSetting" value="true" />
    <add key="TestConfigurationStringSetting" value="Test" />
    <add key="CustomEnumSetting" value="Second" />
    <add key="TestConfigurationSubConfigName" value="TestName" />
    <add key="TestConfigurationSubConfigValue" value="TestValue" />
  </appSettings>
</configuration>
```

Now load up your configuration in either project:

```csharp
var testConfig = Config.Get<TestConfiguration>();
```

That's it. You've mapped in either project a custom configuration object. On the XML configuration you can see its all just mapped from `appSettings` in a flat structure. You have full control over how these setting names are mapped via the `LegacyConfigurationNameAttribute`. Children will be mapped out, however note that on child objects you don't necessarily need to use the `prependChildrenName` option if there are no name collisions in your configuration.

## Alternative usage using custom sections

On the legacy side if you don't wish to flat map your configuration via `appSettings` using the `LegacyConfigurationNameAttribute` you can use a custom section and it will be discovered automatically without defining a traditional `<configSections />` section. Easy!

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <TestConfiguration>
    <add key="BoolSetting" value="true" />
    <add key="StringSetting" value="Test" />
    <add key="CustomEnumSetting" value="Second" />
    <TestConfigurationObject>
      <add key="Name" value="TestName" />
      <add key="Value" value="TestValue" />
    </TestConfigurationObject>
  </TestConfiguration>
</configuration>
```