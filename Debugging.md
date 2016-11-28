The SDK is designed to be as silent as possible and use very few resources. You will therefore not get much information by default in your development console.  

We have 2 different debug log types that can be enabled / disabled (at any time).
* info log
* verbose log

Info log
-----------
Short messages will be output when enabled explaining when some action is being performed by the SDK. Sometimes cropping text / values to make it more readable.

Enable info log when implementing the SDK - remember to **turn it off** in production!
``` c++
EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, SetEnabledInfoLog, true);
```

``` ShellSession
 Info/GameAnalytics: Add DESIGN event: {eventId:someEvent, value:0}
 Info/GameAnalytics: Add DESIGN event: {eventId:someOtherEvent, value:100}
 Info/GameAnalytics: Add ERROR event: {severity:info, message:This is some in}
```

Verbose Log
-------------
Console output when each event is added (all fields) in JSON string format. This is the data being submitted to the GA servers for each event.

Enable verbose log when troubleshooting events.
``` c++
EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, SetEnabledVerboseLog, true);
```

This can result in a lot of text. When troubleshooting/debugging events it is therefore recommended to enable/disable when performing the action that need inspection.

Troubleshooting example.
``` c++
 // enable verbose log
 EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, SetEnabledVerboseLog, true);
 // add event you need to troubleshoot / inspect
 EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, AddDesignEventWithValue, "Some:Event", 100);
 // disable verbose log 
 EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, SetEnabledVerboseLog, false);

```

<br><br>
[**NEXT &nbsp;→**](Verify Implementation)
