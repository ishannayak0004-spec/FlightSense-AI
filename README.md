# ✈️ FlightSense AI

FlightSense AI is an airfare estimation and live flight search project built for **INT395 – Supervised Learning** at Lovely Professional University. Travellers can compare historical fare estimates across Indian airlines, estimate international base fares, and search for current flight offers in Indian rupees.

**[Open the live app on Streamlit](https://flightsense-ai.streamlit.app)**

## What can you do with FlightSense?

| Feature | Try this example | What you’ll see |
| --- | --- | --- |
| Compare Indian airlines | Delhi → Mumbai, Economy, 21 days before departure | Each supported airline’s lowest estimated fare, logo, stops, and journey duration. |
| Estimate an international fare | Delhi → London Heathrow | An estimated one-way Economy base fare in rupees, calculated from airport geography. |
| Search live flights | Delhi → Ranchi on a future date | Current offers returned through Google Flights via SerpApi, including the fare and time checked. |
| Explore historical data | Open Fare Explorer or Model Lab | Historical fare observations, route coverage, and model evaluation results. |

## Run locally

Use Python 3.11 or 3.12. On macOS or Linux, open a terminal and run:

```bash
git clone https://github.com/ishannayak0004-spec/FlightSense-AI.git
cd FlightSense-AI
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m streamlit run streamlit_app.py
```

If the project is already open in VS Code, start with the `python3 -m venv .venv` command in the project terminal. Open the local URL printed by Streamlit, usually **http://localhost:8501**.

The trained models are included, so you can try historical estimates immediately. A good first test is **India model → Delhi → Mumbai → Economy → 21 days before departure**.

## Enable live flight search

1. Get your API key from the [SerpApi dashboard](https://serpapi.com/manage-api-key).
2. Add `.streamlit/secrets.toml` to your project’s `.gitignore` to keep the key private.
3. In the folder containing `streamlit_app.py`, create `.streamlit/secrets.toml` with the following contents:

```toml
[serpapi]
api_key = "YOUR_SERPAPI_KEY"
```

4. Replace the placeholder with your key, save the file, and restart Streamlit.
5. Open **Live flight search**, choose a route and future departure date, and search.

For Streamlit Community Cloud, paste the same TOML into the deployed app’s **Secrets** settings. Keep the real key out of GitHub commits.

## How the models work

### India model

The India model uses **300,153 historical fare listings** collected from EaseMyTrip in February and March 2022. The data covers six airlines and 30 directional routes between Delhi, Mumbai, Bengaluru, Chennai, Hyderabad, and Kolkata.

The model learns from the route, airline, cabin, stops, departure and arrival time windows, journey duration, and days before departure. Three model families were trained: ridge regression, histogram gradient boosting, and a neural network. Validation selected a blend of **85% gradient boosting and 15% neural network** for the app.

| Model | Mean absolute error | Root mean squared error | R² |
| --- | ---: | ---: | ---: |
| Ridge regression | ₹4,225 | ₹7,352 | 0.882 |
| Histogram gradient boosting | ₹2,422 | ₹4,336 | 0.959 |
| Neural network | ₹2,999 | ₹5,240 | 0.940 |
| Deployed blend | ₹2,438 | ₹4,341 | 0.959 |

The test set contained **43,340 listings from 250 flight numbers held out of training**. The deployed blend placed **43.3% of estimates within 10% of the recorded fare**. The R² score measures the share of fare variation explained across the test set.

Historical airline names can appear in comparisons. Delhi → Patna and Delhi → Ranchi fall outside the India model’s training coverage. Both routes can be queried through live search.

### Worldwide model

The worldwide model learns from **2024 international ticket sales originating in Brazil**, published by Brazil’s civil aviation regulator, ANAC. After filtering, the data represented **829,245 sold seats on 1,712 directional routes**. Training used the **1,292 routes** with at least five sold seats.

A Huber regression model uses airport distance and whether the journey crosses continents to estimate a route’s typical one-way Economy base fare. The app converts the USD estimate into INR and displays the exchange-rate date.

On held-out airport pairs, the model achieved a **mean absolute error of US$103.16**, compared with **US$218.55** for a baseline that assigns every route the same fare. A route such as Delhi → London uses a relationship learned from Brazil-origin sales. Its route-specific accuracy remains unmeasured. Taxes, fees, and travel-date availability are outside this estimate.

## Next-day forecasting · In development

The next research question is whether FlightSense can predict **what the same flight will cost tomorrow**. This requires observing the same departure and fare type on consecutive search days.

An initial experiment used historical U.S. Expedia quotes and produced **26,005 matched next-day pairs**. On 853 held-out pairs from one search day, the trained model and the simple prediction “tomorrow’s price stays the same” both averaged **US$0.54 error**.

For India, the collection workflow targets **Delhi → Ranchi** and **Delhi → Patna**. The next milestone is to test forecasts across more observation days and compare them with the unchanged-price baseline. Today, the live search screen displays the provider’s current quote.

## Data sources

| Source | Role in the project |
| --- | --- |
| [Flight Price Prediction – Shubham Bathwal, Kaggle](https://www.kaggle.com/datasets/shubhambathwal/flight-price-prediction) | Historical EaseMyTrip listings for the India model. |
| [ANAC international airfare records](https://sas.anac.gov.br/sas/tarifainternacional/2024/) | Twelve monthly sales files for the worldwide model. |
| [OurAirports](https://ourairports.com/data/) | Airport identifiers, coordinates, and geographic information. |
| [OpenFlights](https://openflights.org/data.php) | Airline directory. The transformed directory is licensed under ODbL 1.0, with individual contents under the Database Contents License. |
| [FlightPrices](https://github.com/dilwong/FlightPrices) | U.S. Expedia observations for the next-day forecasting experiment. |
| [Southern Africa Flight Prices](https://www.kaggle.com/datasets/mazano/southern-africa-flight-prices) and [European fares to Thessaloniki](https://github.com/NMyrsini/Flight-Dataset) | Additional historical observations in Fare Explorer. |
| [SerpApi Google Flights API](https://serpapi.com/google-flights-api) | Live offers retrieved when a traveller searches. |

## Where to find the code

| Path | Purpose |
| --- | --- |
| `streamlit_app.py` | Starts the app and handles live flight searches on the server. |
| `dist/` | Browser interface, JavaScript predictions, exported model weights, and evaluation reports. |
| `ml/train.py` | Trains and evaluates the Indian domestic models. |
| `international/world_train.py` | Trains the international route-level estimator. |
| `forecast/` | Collects fare snapshots and trains the experimental next-day model. |
| `course/` | Supervised learning practicals and results for INT395. |

Python trains the models and exports their parameters to JSON. JavaScript loads those parameters and calculates historical estimates in the browser. Streamlit handles live API requests on the server so the API key stays private.

For training instructions, see the [model training guide](ml/README.md). For the supervised learning exercises, see the [course guide](course/README.md).

## Author

**Ishan Nayak**  
B.Tech Computer Science and Engineering (AI & ML)  
Lovely Professional University  
INT395 – Supervised Learning
