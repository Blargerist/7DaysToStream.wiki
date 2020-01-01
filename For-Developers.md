### Adding Integrations to the App

To add an integration to the app, you need two things:
* A .dll containing classes which extend StreamIntegrationApp.API.IntegrationAction. This goes into a named folder in the Integrations folder of the app.
* A named pipe client connected to the correct pipe. This would generally be in the mod for the game you're adding integration for.

### IntegrationAction .dll
This .dll can be named anything, and only needs to contain classes extending StreamIntegrationApp.API.IntegrationAction. Each of these classes will be used as an action type for configuration.

This .dll goes into a named folder of your choosing in the applications Integrations folder. The name of this folder will be used as the name of the pipe connection. In this folder an Events.txt file should also be added. The Events file will contain JSON for user configuration.

Example:
```
using Newtonsoft.Json;
using StreamIntegrationApp.API;
using System.Collections.Generic;
using System.ComponentModel;

//Class name is used to generate action "type" id for Events config.
//An underscore is added before every capital after the first, and case is lowered. This will be "give_item".
class GiveItem : IntegrationAction {

    //Sets default values for when the action is generated from JSON
    [DefaultValue("ammo9mmBulletBall")]
    [JsonProperty(DefaultValueHandling = DefaultValueHandling.Populate)]
    private readonly string item;
    [DefaultValue(1)]
    [JsonProperty(DefaultValueHandling = DefaultValueHandling.Populate)]
    private readonly int minQuality;
    [DefaultValue(6)]
    [JsonProperty(DefaultValueHandling = DefaultValueHandling.Populate)]
    private readonly int maxQuality;
    [DefaultValue("1")]
    [JsonProperty(DefaultValueHandling = DefaultValueHandling.Populate)]
    private readonly string count;

    public GiveItem(string item, int minQuality, int maxQuality, string count) {
        this.item = item;
        this.minQuality = minQuality;
        this.maxQuality = maxQuality;
        this.count = count;
    }

    //Generates and returns a string to be sent to the integration mod.
    //This string will be what must be handled on the other side of the named pipe to run the correct action.
    //StringToInt uses NCalc to generated an int value from a string, optionally using parameters from the events conditions.
    public override string Execute(string username, string from, Dictionary<string, object> parameters) {
        return $"si_give_item {username} {item} {StringToInt(count, 1, parameters)} {minQuality} {maxQuality}";
    }
}
```

### Named Pipe Client
