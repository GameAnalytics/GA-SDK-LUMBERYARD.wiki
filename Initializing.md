Call this method to initialize using the **game key** and **game secret** for your game. 

``` c++
// Initialize

gameanalytics::GameAnalytics::initialize("[game key]", "[secret key]");
``` 

>:bulb:  
> Don't have any keys yet?<br>
> Head over [here](http://go.gameanalytics.com/signup) and register your game at the GameAnalytics website!

<br>
Below is a common example of the code placed in the **AppDelegate** class.

``` c++  
#include "GameAnalytics.h"

bool AppDelegate::applicationDidFinishLaunching() {
    // ... other code from your project ...

    gameanalytics::GameAnalytics::setEnabledInfoLog(true);
    gameanalytics::GameAnalytics::setEnabledVerboseLog(true);
    
    gameanalytics::GameAnalytics::configureBuild("0.10");

    {
        std::vector<std::string> list;
        list.push_back("gems");
        list.push_back("gold");
        gameanalytics::GameAnalytics::configureAvailableResourceCurrencies(list);
    }

    {
        std::vector<std::string> list;
        list.push_back("boost");
        list.push_back("lives");
        gameanalytics::GameAnalytics::configureAvailableResourceItemTypes(list);
    }

    {
        std::vector<std::string> list;
        list.push_back("ninja");
        list.push_back("samurai");
        gameanalytics::GameAnalytics::configureAvailableCustomDimensions01(list);
    }

    {
        std::vector<std::string> list;
        list.push_back("whale");
        list.push_back("dolphin");
        gameanalytics::GameAnalytics::configureAvailableCustomDimensions02(list);
    }

    {
        std::vector<std::string> list;
        list.push_back("horde");
        list.push_back("alliance");
        gameanalytics::GameAnalytics::configureAvailableCustomDimensions03(list);
    }
    
    gameanalytics::GameAnalytics::initialize("[game key]", "[secret key]");

    return true;
}
```

###Specific for Windows and Mac builds
When running on Windows and Mac platforms Cocos2D has no way to catch when the application exits, so to trigger the end session event add the **AppDelegate.applicationDidEnterBackground()** to **main.cpp** like this:

```c++
int main(int argc, char *argv[])
{
    AppDelegate app;
    int i = Application::getInstance()->run();
    app.applicationDidEnterBackground();
    return i;
}
```

and add **gameanalytics::GameAnalytics::onStop()** to **applicationDidEnterBackground()** in **AppDelegate.cpp** like this:

```c++
// ...other headers
#if (CC_TARGET_PLATFORM == CC_PLATFORM_MAC) || (CC_TARGET_PLATFORM == CC_PLATFORM_WIN32)
#include "cpp/GameAnalytics.h"
#endif

// ...other code

void AppDelegate::applicationDidEnterBackground() {
    // ...other code

#if (CC_TARGET_PLATFORM == CC_PLATFORM_MAC) || (CC_TARGET_PLATFORM == CC_PLATFORM_WIN32)
    gameanalytics::GameAnalytics::onStop();
#endif
}
```

<br><br>
[**NEXT &nbsp;→**](About Events)