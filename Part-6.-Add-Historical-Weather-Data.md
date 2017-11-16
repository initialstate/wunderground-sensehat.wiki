Do you have a personal weather station running already that you'd really love to compare to what Wunderground said the weather was that day? Did you just start streaming from Wunderground, but wish you could add last month's weather to your dashboard? We're here to help!

Wunderground's API is so great that they let you access historical data, too. It does differ slightly from regular streaming, so we'll walk you through it. You can also read about the history part of their API here: [https://www.wunderground.com/weather/api/d/docs?d=data/history](https://www.wunderground.com/weather/api/d/docs?d=data/history)

Basically, you give Wunderground the date you want to look at, and Wunderground will return data that looks like this:
```
  "tempm": "9.4",
  "tempi": "48.9",
  "dewptm": "7.8",
  "dewpti": "46.0",
  "hum": "90",
  "wspdm": "5.6",
  "wspdi": "3.5",
  "wgustm": "-9999.0",
  "wgusti": "-9999.0",
  "wdird": "240",
  "wdire": "WSW",
  "vism": "12.9",
  "visi": "8.0",
  "pressurem": "1004.8",
  "pressurei": "29.68",
  "windchillm": "-999",
  "windchilli": "-999",
  "heatindexm": "-9999",
  "heatindexi": "-9999",
  "precipm": "0.3",
  "precipi": "0.01",
  "conds": "Light Rain",
  "icon": "rain",
  "fog": "0",
  "rain": "1",
  "snow": "0",
  "hail": "0",
  "thunder": "0",
  "tornado": "0",
  "metar": "METAR KSFO 050856Z 24003KT 8SM -RA SCT032 BKN050 OVC060 09/08 A2967 RMK AO2 RAB49 SLP048 P0001 60001 T00940078 55000"
  ```
> "m" at the end means metric and an "i" means imperial

There will be data for each hour of the day approximately.

[<< Part 5: (Bonus) Configure Your Own Weather Alerts](Part-5.-Configure-Your-Own-Weather-Alerts)