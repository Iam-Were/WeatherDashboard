# WeatherDashboard

A small weather card in React. Type a city and it shows the current temperature and conditions from the OpenWeatherMap API (2020).

![React 16](https://img.shields.io/badge/React-16_hooks-149eca) ![Emotion](https://img.shields.io/badge/styling-Emotion-d36ac2) ![OpenWeatherMap](https://img.shields.io/badge/data-OpenWeatherMap-eb6e4b)

```mermaid
flowchart LR
  I[City search<br/>e.g. Sydney,au] -->|fetch, metric units| API[(OpenWeatherMap<br/>/data/2.5/weather)]
  API --> S[useState]
  S --> W[WeatherCard]
  W --> Loc[Location] & Ic[Icon] & Co[Condition]
```

| Path | What it is |
| --- | --- |
| `src/App.js` | Search form and the API call |
| `src/components/WeatherCard/` | The card, split into location, icon and condition |

## Run it

```bash
yarn install
yarn start
```

It opens on http://localhost:3000. `yarn build` makes a production build.
