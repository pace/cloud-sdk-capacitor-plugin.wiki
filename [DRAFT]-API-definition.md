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
- `listAvailableCoFuStations(countries: [String]? = null): Promise<{results: any[]}>;`
    - `countries` takes a list of two-letter ISO 3166 country code; if none are provided, all stations will be returned
    - the content of `results` needs to be defined, but these are the minimum provided information:

        ```json
        {
          "id": "ef6a8dba-8105-47c0-8189-ff5026f67bbe",
          "coordinates": [12.024171,52.394242],
          "brand": "HEM",
          "paymentMethods": ["paypal", "applePay"]
          ...
        }
        ```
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