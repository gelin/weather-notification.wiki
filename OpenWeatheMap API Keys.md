# OpenWeatherMap API

[OpenWeatherMap API](https://openweathermap.org/api) provides free access to weather data.

However, free access assumes only 60 requests/minute for each registered user.

## API Key

To get access to OpenWeatherMap API you [have to](http://openweathermap.org/appid) sign up and generate one or more API keys.

So the API key becomes important data identifying the current OpenWeatherMap user and limiting the number of requests the user can perform.

# Weather Notification app

The application has three points where the key can be provided.

* The key is hardcoded in the Java classes. This is the default key and it's visible in the application sources. It's mostly unwelcome to use this key, because it's publicly available, and the number of it's actual users is unknown.
* The key placed to `core/src/main/res/values/keys.xml` file. This file is not provided with sources and any maintainer can put there his own key. The version of the app available in Google Play has it's own key there.
* The key provided by the end user, entered in the app settings. This is the most preferable way to use OpenWeatherMap API, because each user can have own limits for API queries.

## Recommendations

### For maintainers

Sign up to OpenWeatherMap, take your own key and create the file `core/src/main/res/values/key.xml` with your own OpenWeatherMap API key.

For example:

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="openweathermap_api_key">your_api_key_here</string>
</resources>
```

### For end users

Sign up to OpenWeatherMap, take your own key and put the key to the Weather Notification settings.

![Settings screen](https://bytebucket.org/gelin/weather-notification/raw/default/misc/screenshots/device-2017-08-31-113952.png) 
![Enter the key dialog](https://bytebucket.org/gelin/weather-notification/raw/default/misc/screenshots/device-2017-08-31-114008.png)
