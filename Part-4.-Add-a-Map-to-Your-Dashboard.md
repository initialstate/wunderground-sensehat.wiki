![Dashboard with Map](https://github.com/InitialState/wunderground-sensehat/wiki/img/DashboardWithMap.jpg)
We can easily add a map tile to our dashboard showing the location of our weather stream. You can learn more about the interactive map view in tiles at [the support page](https://support.initialstate.com/hc/en-us/articles/360002745412-Data-View-Type-Map?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Wunderground%20-%20%5BFUS%5D%20-%20Map%20Tile%20Support%20Page). 

### Step 1: Get your Location's Latitude/Longitude Coordinates
![Step 1: Get Coordinates](https://github.com/InitialState/wunderground-sensehat/wiki/img/GetCoordinates.jpg)
You need to get the latitude/longitude coordinates of your location. One way to do this is to go to Google Maps, search for your location, and zoom in to your exact location. In the URL, you will see your latitude/longitude coordinates. In the example above, my coordinates are 35.925298,-86.8679478. Copy your coordinates (you will need them in step 2), and make sure you don't accidentally copy any extra characters from the URL.

### Step 2: Add a New Map Tile
![Step 2: Get API Endpoint](https://support.initialstate.com/hc/article_attachments/360003621712/AddMapTile.png)
- Click on the Edit Tiles link at the top left of your dashboard and select +Add Tile.
- Select the Tile Type to be Map.
- Paste the map coordinates inside of a real-time expression constant assignment (e.g. ="35.9255857,-86.8687994").
- The map should zoom into the location specified and show a dot at that exact latitude/longitude coordinate.

[<< Part 3: Sense HAT Temperature Correction](Part-3.-Sense-HAT-Temperature-Correction) - [Part 5: (Bonus) Configure Your Own Weather Alerts >>](Part-5.-Configure-Your-Own-Weather-Alerts)