Call this method to initialize using the **game key** and **secret key** for your game. 

``` c++
// Initialize
EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, Initialize, "[game key]", "[secret key]");
``` 

>:bulb:  
> Don't have any keys yet?<br>
> Head over [here](http://go.gameanalytics.com/signup) and register your game at the GameAnalytics website!

&nbsp;

Below is a common example of the code placed in the **GameInit** method.

``` c++  
#include "GameAnalytics/GameAnalyticsBus.h"

namespace LYGame
{
    void GameInit()
    {
        // ... other code from your project ...

        EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, SetEnabledInfoLog, true);
        EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, SetEnabledVerboseLog, true);
    
        EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, ConfigureBuild, "0.10");

        {
            AZStd::vector<std::string> list;
            list.push_back("gems");
            list.push_back("gold");
            EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, ConfigureAvailableResourceCurrencies, list);
        }

        {
            AZStd::vector<std::string> list;
            list.push_back("boost");
            list.push_back("lives");
            EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, ConfigureAvailableResourceItemTypes, list);
        }

        {
            AZStd::vector<std::string> list;
            list.push_back("ninja");
            list.push_back("samurai");
            EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, ConfigureAvailableCustomDimensions01, list);
        }

        {
            AZStd::vector<std::string> list;
            list.push_back("whale");
            list.push_back("dolphin");
            EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, ConfigureAvailableCustomDimensions02, list);
        }

        {
            AZStd::vector<std::string> list;
            list.push_back("horde");
            list.push_back("alliance");
            EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, ConfigureAvailableCustomDimensions03, list);
        }
    
        EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, Initialize, "[game key]", "[secret key]");
    }
}
```

&nbsp;

[**NEXT &nbsp;→**](About-Events)