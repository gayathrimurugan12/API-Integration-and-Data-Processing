## API-Integration-and-Data-Processing
## Aim:
To display a Welcome Message based on the user's role or name using If and Switch conditions in UiPath.
## ALGORITHM:
1.Get API Key from a weather provider (e.g., OpenWeatherMap).

2.Use Input Dialog to get the city name.

3.Create the API endpoint URL: Example: "https://api.openweathermap.org/data/2.5/weather?q=London&appid=YOUR_API_KEY&units=metric"

4.Use the HTTP Request activity:

Method: GET

URL: The full endpoint above

Set Output to a variable (e.g., responseWeather)

5.Use Deserialize JSON to parse responseWeather.

6.Extract values like:

Temperature: jsonObject("main")("temp").ToString

Description: jsonObject("weather")(0)("description").ToString

7.Display the result in a Message Box.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2c36a794-7805-4dbf-b23a-58241f43d9b1" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/82e5c9ac-1704-44af-b482-341373589e9a" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/26f59ab1-f4af-4222-b1e6-933253ede085" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f5d85257-ef8d-4674-8b49-4a062b6c54b0" />


## Output:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0b6732cc-da1f-4c24-bf16-000b2605635d" />
<img width="344" height="305" alt="image" src="https://github.com/user-attachments/assets/e9a9fa8a-f3c6-4d44-81d5-de33b063ce83" />


## Result:
Hence we display a Welcome Message based on the user's role or name using If and Switch conditions in UiPath.



