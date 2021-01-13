Rhasspy Weather uses '.ini' format for the config file. The config file will not be created by default but there is a file named config.default which can be copied and renamed.

Per default it looks for a config file named `config.ini` in the folder next to the program that uses it. This path and name can be set with `rhasspy_weather.config.set_config_path(path)`. This should be called before the config is first read in (before the first `rhasspy_weather.config_get_config()`. If rhasspy weather is used with `rhasspy_weather.weather.get_weather_forecast(intent_message)` then the path can be given as an optional argument and will be set before the config is loaded. 

If no config file is found at the path specified then rhasspy weather will look for files named `rhasspy_weather_config.ini`, `config.ini` or `rhasspy_weather.ini` in the same folder as the caller or in `$HOME/.config/rhasspy_weather` ($HOME stands for the home folder of the current user/user using rhasspy weather). If there is no config file in either of those paths then rhasspy weather will quit with an error.

The config has a few sections that are used by every part of rhasspy weather, and it can have optional sections depending on things like selected output or api.

Here are the basic sections with explanations:
```
[General]
api=openweathermap
parser=rhasspy_intent
output=console log
output_template=rhasspy.json
units=metric
timezone=Europe/Berlin
locale=english
```
Here the weather api can be set, the parser for the input and the output settings. 'output' can take one or more different output modules (found in rhasspy_weather.output and separated by space) that the output of questions is sent to, 'output_template' sets the content of the output. Templates can be found in rhasspy_weather.output_templates. Other settings here are the timezone (valid timezones found [here](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)), the units used and the locale which sets the language of both input and output. In theory all values of
```
[Weather]
temp_warm=20
temp_cold=5
level_of_detail=False
```
temp_warm is the minimum temperature that is considered warm, temp_cold the maximum temperature to be considered cold and level_of_detail governs how much detail is included in the response. If it is set to true then the answer to questions asked about the weather of a full day are split into morning, afternoon and evening, if set to False it will be one answer for everything.
```
[Location]
city=Berlin
zipcode=
country_code=
lat=
lon=
```
This are the settings used if a question without a location in it is asked. Only the city is required, other values can be left empty without problem. zipcode and country_code work in a pair, in only one is set, nothing will change. The same is true for lat and lon.