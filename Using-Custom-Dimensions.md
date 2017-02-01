GameAnalytics support the use of 3 custom dimensions.

* Custom01
* Custom02
* Custom03

During the game it is possible to set the **active** value for each custom dimension dynamically. Once a dimension is set it will be **persisted** across sessions/game-start and automatically be added to these event categories.
* Business
* Resource
* Progression

Setting each custom dimension. To reset a set custom dimension simply just set it to empty string.
``` c++
EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, SetCustomDimension01, "ninja");
EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, SetCustomDimension02, "dolphin");
EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, SetCustomDimension03, "horde");

// reset custom dimention 3
EBUS_EVENT(GameAnalytics::GameAnalyticsRequestBus, SetCustomDimension03, "");
```

Field            | Type    | Description | Example
:---------------- | :------- | :------------- | :-----------
customDimension  | string  | One of the available dimension values set in the [configuration phase](Configuration). Will persist cross session. Set to empty string to reset. | ninja

<br>
> :information_source: <br>
> Read more about custom dimensions [here](http://www.gameanalytics.com/docs/custom-dimensions).


<br><br>
[**NEXT &nbsp;→**](User Information)