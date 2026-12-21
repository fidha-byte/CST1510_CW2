# <COVID-19 Reports and Statistics>

<This app lets you check out COVID-19 stats, reports, and updates. It's an easy way to keep up all the countries cases and actually understand what the numbers mean.>

**Data:** <This data comes from an API key, the one Ive used is, https://disease.sh/v3/covid-19/countries>

## Run it

```
python -m pip install -r requirements.txt
python fetch_data.py        # get the data from the API
python load_data.py         # put it in the database
streamlit run main.py       # start the app
```

To use the Ask AI page, copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml` and put your key in it (never upload that file).

## What is in it

| File | Job |
|---|---|
| `fetch_data.py` | gets the data from the API |
| `load_data.py` | copies it into the database |
| `main.py`, `pages/` | the Streamlit app |
| `app_model/` | the code: database, users, data, login state, AI |