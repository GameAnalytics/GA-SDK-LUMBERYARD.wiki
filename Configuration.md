The **configuration phase** happens **before initialization** is called. The available configuration options are listed here.
- build
- custom userId
- available (allowed) custom dimensions
- available (allowed) resource currencies
- available (allowed) resource item types

<br>
**Build**

Build is used to specify the current version of your game. Specify it using a string. Recommended to use a 3 digit version like [major].[minor].[patch] 
``` c++
 // Set build version
 EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, ConfigureBuild, "android 1.0.0");
```

<br>
**Custom userId**

The SDK will **automatically generate a user id** and this is perfectly fine for almost all cases.  
Sometimes it is useful to supply this user_id manually - for example if you download raw data for processing and need to match your internal user id (could be a database index on your user table) to the data collected through GameAnalytics. **Do not use a custom userId** unless you **have a specific need** for using it.

<br>
Note that if you introduce this into a game that is already deployed (using the automatic id) it will start counting existing users as **new users** and your metrics will be affected. Use this from the start of the app lifetime when you need. 

``` c++
 EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, ConfigureUserId, "user1234567879");
```
<br>
**Specifying allowed values**

For certain types it is required to define a whitelist containing possible unique values during the configuration phase. When the SDK is being used (after initialization) **only the specified values** will be allowed. **20** values are allowed for each list.

<br>
> :information_source: <br>
> Processing many unique dimension values can be taxing for our servers. A few games with a poor implementation can seriously increase our cost and affect stability. Games will be blocked if they submit too many unique dimension values. We have this configuration requirement to guide users into planning what dimension values can be used.

<br>
``` c++
{
    AZStd::vector<string> list;
    list.push_back("gems");
    list.push_back("gold");
    EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, ConfigureAvailableResourceCurrencies, list);
}
{
    std::vector<std::string> list;
    list.push_back("boost");
    list.push_back("lives");
    EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, ConfigureAvailableResourceItemTypes, list);
}
{
    std::vector<std::string> list;
    list.push_back("ninja");
    list.push_back("samurai");
    EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, ConfigureAvailableCustomDimensions01, list);
}
{
    std::vector<std::string> list;
    list.push_back("whale");
    list.push_back("dolphin");
    EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, ConfigureAvailableCustomDimensions02, list);
}
{
    std::vector<std::string> list;
    list.push_back("horde");
    list.push_back("alliance");
    EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, ConfigureAvailableCustomDimensions03, list);
}
```
<br>
>:information_source:  
> Each **resource currency** string should only contain [A-Za-z] characters.  

<br><br>
[**NEXT &nbsp;→**](Initializing)