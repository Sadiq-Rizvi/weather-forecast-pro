# WEATHER FORECAST WEB APPLICATION
## SYSTEM FLOWCHART

---

## MAIN APPLICATION FLOWCHART

```
┌─────────────────────────────────────────────┐
│          START APPLICATION                   │
│     (User opens index.html in browser)      │
└───────────────┬─────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────┐
│        LOAD HTML, CSS, JAVASCRIPT            │
│   - Display search interface                 │
│   - Show gradient background                 │
│   - Initialize event listeners               │
└───────────────┬─────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────┐
│       WAIT FOR USER INPUT                    │
│   (Display empty search box)                 │
└───────────────┬─────────────────────────────┘
                │
                ▼
        ┌───────┴───────┐
        │               │
        ▼               ▼
┌─────────────┐  ┌─────────────┐
│ User Types  │  │User Clicks  │
│ City Name   │  │Search Button│
│ (≥2 letters)│  │             │
└──────┬──────┘  └──────┬──────┘
       │                │
       ▼                │
┌─────────────────┐    │
│ AUTOCOMPLETE    │    │
│   PROCESS       │    │
│ (See Chart 2)   │    │
└─────────────────┘    │
                       │
                       ▼
        ┌──────────────────────────┐
        │   VALIDATE INPUT          │
        │ Is city name entered?     │
        └───────┬──────────────────┘
                │
         ┌──────┴──────┐
         │             │
    YES  │             │ NO
         ▼             ▼
┌──────────────┐  ┌─────────────┐
│ PROCEED TO   │  │Display Error│
│ FETCH WEATHER│  │"Enter City" │
└──────┬───────┘  └──────┬──────┘
       │                 │
       ▼                 ▼
┌──────────────────┐    BACK TO
│ API KEY CHECK    │    WAIT FOR
│ Is key valid?    │    INPUT
└───────┬──────────┘
        │
  ┌─────┴─────┐
  │           │
YES│           │NO
  ▼           ▼
┌────┐  ┌──────────┐
│CALL│  │Show Error│
│API │  │Invalid   │
└─┬──┘  │API Key   │
  │     └────┬─────┘
  │          │
  ▼          ▼
┌──────────────┐
│SHOW LOADING  │
│"Loading..."  │
│Disable button│
└──────┬───────┘
       │
       ▼
┌──────────────────────────────────┐
│  MAKE API REQUEST                 │
│  (Fetch Weather Data - Chart 3)   │
└───────────────┬──────────────────┘
                │
         ┌──────┴──────┐
         │             │
   SUCCESS│             │ERROR
         ▼             ▼
┌──────────────┐  ┌────────────┐
│PARSE JSON    │  │Handle Error│
│DATA          │  │Show Message│
└──────┬───────┘  └─────┬──────┘
       │                │
       ▼                ▼
┌──────────────┐   RETURN TO
│FORMAT DATA   │   WAIT STATE
│(Chart 4)     │
└──────┬───────┘
       │
       ▼
┌──────────────────┐
│DISPLAY WEATHER   │
│(Chart 5)         │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│HIDE LOADING      │
│Enable Search Btn │
│Clear Input Field │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│BACK TO WAIT FOR  │
│USER INPUT        │
│(Ready for next   │
│ search)          │
└──────────────────┘
```

---

## CHART 2: AUTOCOMPLETE PROCESS FLOW

```
┌─────────────────────────────────────┐
│  USER TYPES IN SEARCH BOX           │
│  (Input Event Triggered)             │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  CLEAR PREVIOUS TIMEOUT             │
│  (Debounce mechanism)                │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  CHECK INPUT LENGTH                 │
│  Is length >= 2 characters?         │
└──────────────┬──────────────────────┘
               │
        ┌──────┴──────┐
        │             │
    YES │             │ NO
        ▼             ▼
┌──────────────┐  ┌────────────┐
│WAIT 500ms    │  │HIDE        │
│(Debounce)    │  │SUGGESTIONS │
└──────┬───────┘  └────────────┘
       │
       ▼
┌──────────────────────────────────┐
│  CALL GEOCODING API              │
│  Query: cityName + ",IN"         │
│  Limit: 10 results               │
└───────────────┬──────────────────┘
                │
         ┌──────┴──────┐
         │             │
   SUCCESS│             │ERROR
         ▼             ▼
┌──────────────┐  ┌────────────┐
│GET CITY LIST │  │Hide        │
│(JSON Array)  │  │Suggestions │
└──────┬───────┘  └────────────┘
       │
       ▼
┌──────────────────────┐
│FILTER FOR INDIAN     │
│CITIES ONLY           │
│(country === "IN")    │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ANY CITIES FOUND?     │
└──────┬───────────────┘
       │
  ┌────┴────┐
YES│         │NO
   ▼         ▼
┌─────┐  ┌─────────┐
│LOOP │  │HIDE     │
│EACH │  │DROPDOWN │
│CITY │  └─────────┘
└──┬──┘
   │
   ▼
┌─────────────────────────┐
│CREATE SUGGESTION ITEM   │
│- City Name (bold)       │
│- State, Country (small) │
└──────┬──────────────────┘
       │
       ▼
┌─────────────────────────┐
│ADD CLICK EVENT          │
│On click: Fill input &   │
│         Fetch weather   │
└──────┬──────────────────┘
       │
       ▼
┌─────────────────────────┐
│ADD TO DROPDOWN LIST     │
└──────┬──────────────────┘
       │
       ▼
┌─────────────────────────┐
│SHOW DROPDOWN            │
│(Display all suggestions)│
└─────────────────────────┘
```

---

## CHART 3: API REQUEST FLOW

```
┌─────────────────────────────────────┐
│  INITIATE API REQUEST                │
│  City: [user input]                  │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  BUILD API URL                       │
│  Base: api.openweathermap.org       │
│  Endpoint: /data/2.5/weather        │
│  Params: ?q=city&appid=key&         │
│          units=metric                │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  SEND HTTP GET REQUEST              │
│  (Using Fetch API)                   │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  WAIT FOR SERVER RESPONSE           │
└──────────────┬──────────────────────┘
               │
        ┌──────┴──────┐
        │             │
  SUCCESS│             │ERROR
        ▼             ▼
┌──────────────┐  ┌────────────────┐
│CHECK STATUS  │  │Network Error   │
│Code          │  │Show message    │
└──────┬───────┘  └────────────────┘
       │
  ┌────┴────┐
  │         │
200│      Other
  │      Codes
  ▼         ▼
┌───┐  ┌───────────────┐
│OK │  │CHECK CODE:    │
└─┬─┘  │404: Not Found │
  │    │401: Invalid   │
  │    │     API Key   │
  │    │500: Server    │
  │    │     Error     │
  │    └───────────────┘
  │
  ▼
┌─────────────────┐
│PARSE JSON       │
│RESPONSE         │
└─────┬───────────┘
      │
      ▼
┌─────────────────┐
│RETURN DATA      │
│TO DISPLAY       │
│FUNCTION         │
└─────────────────┘
```

---

## CHART 4: DATA PROCESSING FLOW

```
┌─────────────────────────────────────┐
│  RECEIVE JSON DATA FROM API         │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  EXTRACT TEMPERATURE DATA           │
│  - data.main.temp                    │
│  - data.main.feels_like              │
│  - data.main.temp_min                │
│  - data.main.temp_max                │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  FORMAT TEMPERATURE                 │
│  - Convert to 1 decimal place        │
│  - Add °C symbol                     │
│  Example: 25.3°C                     │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  EXTRACT WEATHER DETAILS            │
│  - Humidity (data.main.humidity)     │
│  - Pressure (data.main.pressure)     │
│  - Wind Speed (data.wind.speed)      │
│  - Visibility (data.visibility)      │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  FORMAT WIND SPEED                  │
│  - Convert to 1 decimal              │
│  - Add m/s unit                      │
│  Example: 3.5 m/s                    │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  CONVERT VISIBILITY                 │
│  - Divide by 1000 (m to km)          │
│  - Format to 1 decimal               │
│  - Add km unit                       │
│  Example: 10.0 km                    │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  EXTRACT LOCATION DATA              │
│  - City name (data.name)             │
│  - Country code (data.sys.country)   │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  EXTRACT WEATHER CONDITION          │
│  - Description (data.weather[0]...   │
│                .description)         │
│  - Icon code (data.weather[0].icon)  │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  BUILD ICON URL                     │
│  URL: openweathermap.org/img/wn/    │
│       {iconCode}@4x.png              │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  GENERATE TIMESTAMP                 │
│  - Get current date/time             │
│  - Format: HH:MM, DD MMM YYYY        │
│  Example: 02:30, 04 Feb 2026         │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  PACKAGE ALL FORMATTED DATA         │
│  Ready for display                   │
└─────────────────────────────────────┘
```

---

## CHART 5: UI UPDATE FLOW

```
┌─────────────────────────────────────┐
│  RECEIVE FORMATTED DATA             │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  CLEAR ERROR MESSAGES               │
│  errorMessage.textContent = ''       │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  UPDATE CITY INFORMATION            │
│  - Set city name in <h2>             │
│  - Set country code in <p>           │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  UPDATE TEMPERATURE DISPLAY         │
│  - Main temperature (large)          │
│  - Feels like temperature            │
│  - Min/Max temperature range         │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  UPDATE WEATHER ICON                │
│  - Set image source URL              │
│  - Set alt text                      │
│  - Make image visible                │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  UPDATE WEATHER DESCRIPTION         │
│  - Set condition text                │
│  - Capitalize first letter           │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  UPDATE HUMIDITY BOX                │
│  - Set percentage value              │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  UPDATE WIND SPEED BOX              │
│  - Set speed with unit (m/s)         │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  UPDATE PRESSURE BOX                │
│  - Set pressure with unit (hPa)      │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  UPDATE VISIBILITY BOX              │
│  - Set distance with unit (km)       │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  UPDATE TIMESTAMP                   │
│  - Set "Last updated" time/date      │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  APPLY ANIMATIONS                   │
│  - Fade in effect                    │
│  - Slide up transition               │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  SHOW WEATHER INFO SECTION          │
│  - Remove 'hidden' class             │
│  - Make entire section visible       │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  RESET UI ELEMENTS                  │
│  - Clear input field                 │
│  - Hide loading state                │
│  - Enable search button              │
│  - Change button text to "Search"    │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  UI UPDATE COMPLETE                 │
│  Ready for next search               │
└─────────────────────────────────────┘
```

---

## ERROR HANDLING FLOWCHART

```
┌─────────────────────────────────────┐
│  ERROR DETECTED                     │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  IDENTIFY ERROR TYPE                │
└──────────────┬──────────────────────┘
               │
      ┌────────┼────────┬────────┐
      │        │        │        │
      ▼        ▼        ▼        ▼
┌─────────┐ ┌────┐ ┌────┐ ┌──────┐
│Empty    │ │404 │ │401 │ │Network│
│Input    │ │Not │ │API │ │Error  │
│         │ │Found│ │Key │ │       │
└────┬────┘ └─┬──┘ └─┬──┘ └───┬───┘
     │        │      │        │
     ▼        ▼      ▼        ▼
┌─────────────────────────────────┐
│  GENERATE ERROR MESSAGE         │
│  - "Please enter city name"     │
│  - "City not found"             │
│  - "Invalid API key"            │
│  - "Unable to fetch data"       │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│  CALL showError() FUNCTION      │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│  DISPLAY ERROR MESSAGE          │
│  - Show in red text             │
│  - Center aligned               │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│  HIDE WEATHER INFO SECTION      │
│  - Add 'hidden' class           │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│  RESET BUTTON STATE             │
│  - Enable button                │
│  - Change text to "Search"      │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│  WAIT FOR USER ACTION           │
│  User can try again             │
└─────────────────────────────────┘
```

---

## EVENT FLOW DIAGRAM

```
USER EVENTS                    SYSTEM RESPONSE
─────────────                  ───────────────

┌──────────────┐
│ Page Load    │──────────────────────────┐
└──────────────┘                          ▼
                            ┌─────────────────────────┐
                            │ Initialize Application  │
                            │ - Load HTML/CSS/JS      │
                            │ - Attach event listeners│
                            └─────────────────────────┘

┌──────────────┐
│ Type in      │──────────────────────────┐
│ Search Box   │                          ▼
└──────────────┘            ┌─────────────────────────┐
                            │ Input Event Fired       │
                            │ - Check length          │
                            │ - Start debounce timer  │
                            │ - Call searchCities()   │
                            └─────────────────────────┘

┌──────────────┐
│ Stop Typing  │──────────────────────────┐
└──────────────┘                          ▼
                            ┌─────────────────────────┐
                            │ After 500ms             │
                            │ - Fetch city suggestions│
                            │ - Display dropdown      │
                            └─────────────────────────┘

┌──────────────┐
│ Click        │──────────────────────────┐
│ Suggestion   │                          ▼
└──────────────┘            ┌─────────────────────────┐
                            │ Fill Input Field        │
                            │ - Call getWeatherData() │
                            │ - Hide dropdown         │
                            └─────────────────────────┘

┌──────────────┐
│ Press Enter  │──────────────────────────┐
│ or Click     │                          ▼
│ Search Btn   │            ┌─────────────────────────┐
└──────────────┘            │ Validate & Fetch        │
                            │ - Show loading          │
                            │ - Make API request      │
                            │ - Display results       │
                            └─────────────────────────┘

┌──────────────┐
│ Click        │──────────────────────────┐
│ Outside      │                          ▼
│ Suggestions  │            ┌─────────────────────────┐
└──────────────┘            │ Hide Suggestions        │
                            │ - Close dropdown        │
                            └─────────────────────────┘
```

---

## DATA STRUCTURE DIAGRAM

```
API RESPONSE JSON STRUCTURE:
─────────────────────────────

{
  "coord": {
    "lon": 77.21,
    "lat": 28.67
  },
  "weather": [
    {
      "id": 721,
      "main": "Haze",
      "description": "haze",
      "icon": "50d"  ─────────────┐
    }                            │
  ],                             │
  "main": {                      │
    "temp": 25.3,  ──────────┐   │
    "feels_like": 24.8,  ────┼───┼─── Extract
    "temp_min": 23.0,  ──────┼───┼─── & Display
    "temp_max": 27.0,  ──────┼───┼─── These
    "pressure": 1013,  ──────┼───┼─── Values
    "humidity": 60  ─────────┼───┼───
  },                          │   │
  "visibility": 10000,  ──────┼───┼───
  "wind": {                   │   │
    "speed": 3.5  ────────────┼───┼───
  },                          │   │
  "sys": {                    │   │
    "country": "IN"  ─────────┼───┼───
  },                          │   │
  "name": "Delhi"  ───────────┼───┼───
}                             │   │
                              │   │
                              ▼   ▼
            ┌─────────────────────────────────┐
            │   DISPLAY IN UI                 │
            │                                 │
            │   City: Delhi, IN               │
            │   Temp: 25.3°C                  │
            │   Feels: 24.8°C                 │
            │   Min/Max: 23.0°C / 27.0°C      │
            │   Humidity: 60%                 │
            │   Wind: 3.5 m/s                 │
            │   Pressure: 1013 hPa            │
            │   Visibility: 10.0 km           │
            │   Condition: Haze (with icon)   │
            └─────────────────────────────────┘
```

---

## COMPONENT INTERACTION DIAGRAM

```
┌───────────────────────────────────────────────────────────┐
│                    BROWSER (CLIENT SIDE)                   │
│                                                            │
│  ┌──────────────┐    ┌──────────────┐    ┌────────────┐  │
│  │   HTML       │    │     CSS      │    │ JavaScript │  │
│  │              │    │              │    │            │  │
│  │ - Structure  │◄───┤ - Styling    │◄───┤ - Logic    │  │
│  │ - Input Box  │    │ - Layout     │    │ - Events   │  │
│  │ - Display    │    │ - Colors     │    │ - API Call │  │
│  │   Elements   │    │ - Animation  │    │ - Update   │  │
│  └──────────────┘    └──────────────┘    └─────┬──────┘  │
│                                                  │         │
└──────────────────────────────────────────────────┼─────────┘
                                                   │
                                    HTTP Request   │
                                    (Fetch API)    │
                                                   │
                                                   ▼
┌───────────────────────────────────────────────────────────┐
│                    INTERNET / NETWORK                      │
└───────────────────────────────────────────────────────────┘
                                                   │
                                                   │
                                                   ▼
┌───────────────────────────────────────────────────────────┐
│              OPENWEATHERMAP API (SERVER SIDE)              │
│                                                            │
│  ┌──────────────┐    ┌──────────────┐    ┌────────────┐  │
│  │  Geocoding   │    │   Weather    │    │  Database  │  │
│  │     API      │    │    Data API  │    │            │  │
│  │              │    │              │    │ - Cities   │  │
│  │ - Search     │◄───┤ - Current    │◄───┤ - Weather  │  │
│  │   Cities     │    │   Weather    │    │   Data     │  │
│  │ - Suggestions│    │ - Forecast   │    │ - Icons    │  │
│  └──────┬───────┘    └──────┬───────┘    └────────────┘  │
│         │                   │                             │
│         └───────┬───────────┘                             │
│                 │ JSON Response                           │
└─────────────────┼─────────────────────────────────────────┘
                  │
                  ▼
┌───────────────────────────────────────────────────────────┐
│                 BACK TO BROWSER                            │
│                 - Parse JSON                               │
│                 - Format Data                              │
│                 - Update UI                                │
└───────────────────────────────────────────────────────────┘
```

---

## SYSTEM STATES DIAGRAM

```
┌─────────────────┐
│  INITIAL STATE  │
│  - Empty input  │
│  - No data      │
│  - Search ready │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  TYPING STATE   │
│  - User typing  │
│  - Suggestions  │
│    appearing    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ LOADING STATE   │
│  - "Loading..." │
│  - Button       │
│    disabled     │
│  - Spinner (opt)│
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
SUCCESS    ERROR
    │         │
    ▼         ▼
┌───────┐  ┌───────┐
│SUCCESS│  │ERROR  │
│STATE  │  │STATE  │
│       │  │       │
│-Weather│  │-Error │
│ shown │  │ msg   │
│-All   │  │-Retry │
│ data  │  │ option│
│-Icons │  │       │
└───┬───┘  └───┬───┘
    │          │
    └────┬─────┘
         │
         ▼
┌─────────────────┐
│   READY STATE   │
│  - Can search   │
│    again        │
│  - Input clear  │
└─────────────────┘
```

---

*End of Flowchart Documentation*
