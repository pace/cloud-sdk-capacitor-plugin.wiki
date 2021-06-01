### Interfaces

- `setup(config: Configuration)`
    - `Configuration`

        ```json
        {
          "apiKey": "43e6f168-c7c4-4996-86fa-79fac42a6e8e",
          "authenticationMode": "web"/"native", // default: "web"
          "environment": "production"/"stage"/"sandbox", // default: "production"
        }
        ```
- `getNearbyGasStations(coordinate: [Double, Double], radius: Double): Promise<{results: any[]}>`
      
```json
      {
        "id": "ef6a8dba-8105-47c0-8189-ff5026f67bbe",
        "coordinates": [12.024171,52.394242],
        "name": "Some gas station",
        "isConnectedFuelingAvailable": true,
        "lastUpdated": Date,
        "address": {
          "countryCode": "DE",
          "city": "Berlin",
          "zipCode": "12345",
          "street": "Some street name",
          "houseNumber": "42",
        },
        "fuelPrices": [
          {
            "fuelType": "diesel",
            "productName": "Diesel",
            "price": 1.359,
            "unit": "L",
            "currency": "EUR",
            "priceFormatting": "d.dds",
            "updated": 1622030266 // Unix time in seconds, Double
          },
          {
            "fuelType": "ron98e5",
            "productName": "Super Plus",
            "price": 1.559,
            "unit": "L",
            "currency": "EUR",
            "priceFormatting": "d.dds",
            "updated": 1622030266
          }
        ],
        "openingHours": [
          {
            "day": "monday",
            "hours": [["0","5"], ["20","0"]] // open, 24h format
          },
          {
            "day": "tuesday",
            "hours": [["0","5"], ["20","0"]]
          },
          {  
            "day": "saturday",
            "hours": [["7", "22:30"]]
          }
        ]
      }
```

#### OpeningHours
- Contains only the days and hours for when the station is open
- 24h format -> 0 - 23
- `hours`: `[from, to]`
---

- `isPoiInRange(poiId: String): Promise<{result: boolean}>;`
- `checkForLocalApps(): Promise<{results: any[]}>`
    - `results`: A list of `AppData` object (localized based on system's language)

        ```json
        {
          "title": "PACE Connected Fueling",
          "subtitle": "Pay at the pump",
          "icon": [{
            "src": "logo.png",
            "size": "240x250",
            "type": "image/png"
          }],
          "appBaseUrl": "fuel.site",
          "appStartUrl": "fuel.site?r=ef6a8dba-8105-47c0-8189-ff5026f67bbe",
          "themeColor": "#57C2E4",
          "backgroundColor": "#222424",
          "textColor": "#121414"
        }
        ```

        - The icon can be retrieved by appending the `src` to the `appBaseUrl`
- `startApp(url: String)`
- `startApp(app: App)` // `App` can be `transaction`, `fueling`, `payment`