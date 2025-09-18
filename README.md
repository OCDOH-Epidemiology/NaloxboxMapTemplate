# Getting Started: Setting Up the NaloxBox Map

To edit and deploy the NaloxBox map, you will need the following tools, accounts, and some basic coding experience. Please follow the checklist below to ensure you have everything set up before you begin.

---

## 1. Required Accounts

- **Mapbox Account**  
  Sign up at: [Mapbox Signup](https://account.mapbox.com/auth/signup/?page=/)  
  _Purpose: To access Mapbox APIs and obtain your access token for map display._

- **Formspree Account**  
  Register at: [Formspree Signup](https://formspree.io/register)  
  _Purpose: To handle form submissions (if your map includes a contact or feedback form)._

- **GitHub Account**  
  Sign up at: [GitHub](https://github.com/signup?source=form-home-signup&user_email=)  
  _Purpose: To access, edit, and version-control the project code._

---

## 2. Required Software

- **Microsoft Excel**  
  _Purpose: To manage and update location data for the map._

- **Power Automate**  
  _Purpose: To automate emails being sent from Formspree to specific people_

- **Microsoft Forms**  
  _Purpose: To capture the feedback of users of the naloxbox map to map adjustments the map_

- **Visual Studio Code**  
   _Purpose: To edit code files (HTML, CSS, JavaScript, Python) with syntax highlighting, extensions, and integrated terminal for running scripts. VS Code is a free, user-friendly code editor recommended for this project._

- **Python 3.9+**  
  _Purpose: To run scripts that automate updating map data, such as converting Excel location files to GeoJSON and updating county borders. Python 3.9+ is required for compatibility with the provided automation scripts._

---

## 3. Coding Skills Needed

You should be comfortable with the following technologies to edit and maintain the NaloxBox map:

- **HTML** – for editing the structure of the web page.
- **CSS** – for styling the map and page elements.
- **JavaScript** – for map interactivity and data handling.
- **Python** – for processing and converting location data (e.g., using scripts to generate GeoJSON).

---
## Creation of Mapbox account 
Create your aacount for [Mapbox](https://account.mapbox.com/auth/signup/?page=/) 

![GUI screenshot](Pictures/mapbox/mapbox_createaccount.png)

Create an [access token](https://console.mapbox.com/account/access-tokens/) 
Copy that token key and place it in the "map.js" file.

Here is an example of the code. It will be at the top of the "map.js" file.
```bash
 // Mapbox access token
    mapboxgl.accessToken =
        "ENTER_TOKEN_KEY_HERE";
```


## How to Update the County Border

1. Install Python 3.9+.
2. Double-click `CountyBorderUpdater.py` (or run `python CountyBorderUpdater.py`). A small window opens.
3. Enter the county and state, e.g. `Orange County` and `New York`.
4. Click "Update Border". This fetches the boundary from OpenStreetMap and saves it to `CountyBorder.geojson` (you can select a different path if you want).
5. Open or refresh `index.html` in your browser. The map will automatically fit to the new county border.

If the fetch fails, wait a minute and try again — OSM services may rate-limit requests.

## Updating locations from Excel

1. Enter the naloxbox information into the "Locations File for Naloxbox" excel file
   - Address (Enter street address)
   - Name (Enter location name)
   - Narcan Location (Describe where the user can find the narcan)
   - Hours ()
   - Longitude (Enter the longitude of the location)
   - Latitude (Enter the latitude of the location)
   - Location_type (naloxbox,dispenser, etc)

2. Save and close the excel file
3. Run the gui_autogeo.py
   <br>
   ![GUI screenshot](Pictures/gui_autogeo/gui_autogeo%201.png)
   <br>
   - Updated Locations Excel: This is the "Locations File for Naloxbox.xlsx". Browse for this location.
   - Output GeoJSON: Find the location of the "Extended_GeoJSON_Locations.geojson".
   - Default location_type (if missing): It's defaulted to a naloxbox (This is so the marker will match on the map).
   - Update GeoJSON: Press this button and it will update the "Extended_GeoJSON_Locations.geojson" file.

```bash
python AutoGeo.py excel "Locations File for Naloxbox.xlsx" "Extended_GeoJSON_Locations.geojson"
```

---
