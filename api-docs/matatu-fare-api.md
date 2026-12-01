# Matatu Fare Prediction API

A REST API that predicts matatu fares in Nairobi from trip details, powered by a machine learning model. Send a trip as JSON and receive an estimated fare in Kenyan shillings.

## Try it live

- **Web app:** [joywalukaya.github.io/Nairobi-matatu-fare-prediction](https://joywalukaya.github.io/Nairobi-matatu-fare-prediction/) — pick a trip and get a fare in the browser.
- **Interactive API docs:** [the Swagger page](https://nairobi-matatu-fare-prediction.onrender.com/docs) — call the API directly from your browser, no code needed. Open `/predict`, click **Try it out**, edit the trip, and run it.

## Base URL

```
https://nairobi-matatu-fare-prediction.onrender.com
```

## Authentication

None. The API is open and requires no key.

## Endpoints

### GET /

Health check. Confirms the API is running.

**Response 200**

```json
{ "message": "Matatu Fare Prediction API is running" }
```

### POST /predict

Returns a predicted fare for a single trip.

**Request body**

| Field | Type | Description |
|-------|------|-------------|
| route | string | One of the supported routes (see below) |
| distance_km | integer | Trip distance in kilometres, 1 to 60 |
| hour_of_day | integer | Hour on a 24 hour clock, 0 to 23 |
| day | string | Day of the week, Monday to Sunday |
| traffic | string | Either `light` or `heavy` |

**Supported routes**

```
Mlolongo-CBD, Rongai-CBD, Juja-Thika, Thika-CBD, Kitengela-CBD,
Ngong-CBD, Kikuyu-CBD, Kasarani-CBD, Embakasi-CBD, Westlands-CBD,
Rongai-Karen, Thika-Ruiru, Kitengela-Rongai, Kasarani-Ruaka,
Embakasi-Buruburu, Ngong-Rongai
```

**Example request**

```bash
curl -X POST "https://nairobi-matatu-fare-prediction.onrender.com/predict" \
  -H "Content-Type: application/json" \
  -d '{"route": "Mlolongo-CBD", "distance_km": 22, "hour_of_day": 8, "day": "Monday", "traffic": "heavy"}'
```

**Example response 200**

```json
{ "predicted_fare_kes": 133 }
```

**In Python**

```python
import requests

response = requests.post(
    "https://nairobi-matatu-fare-prediction.onrender.com/predict",
    json={
        "route": "Mlolongo-CBD",
        "distance_km": 22,
        "hour_of_day": 8,
        "day": "Monday",
        "traffic": "heavy"
    }
)
print(response.json())
```

## Errors

**400 Bad Request** is returned when a value is outside the allowed set, for example an unknown route or an hour above 23.

```json
{ "detail": "hour_of_day must be between 0 and 23" }
```

**422 Unprocessable Entity** is returned automatically when a field is missing or has the wrong type, for example text where a number is expected.

## Notes

- The API is hosted on a free tier, so the first request after a period of inactivity can take up to 30 seconds while the server wakes.
- Fares are estimates from a model trained on a dataset calibrated to real Nairobi fares, not official published rates.
