<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Sina Mohammadpour Farshbaf. Maps, business platforms and energy forecasting" width="100%">
</picture>

I build business systems, process automation and websites, mostly with Python and React and mostly for Persian-language, right-to-left use. I also do research on energy forecasting and battery storage.

**Contact:** [sinampf84@gmail.com](mailto:sinampf84@gmail.com) · [LinkedIn](https://www.linkedin.com/in/sina-farshabf-b59303298)

## Selected projects

I wrote these three systems on my own. Their repositories are private, so product names, client names and real data are left out.

### Industrial marketplace

A platform that takes an industrial order from request to tender, inspection and settlement.

<img src="assets/marketplace.png" alt="Analytics page with request counts, response time, acceptance rate, a monthly chart and a funnel" width="100%">

<sub>The analytics page, filled with sample data.</sub>

- Workflow steps are stored as data and checked by rules, so a process can change without rewriting the engine.
- A tender cannot be awarded below a minimum number of bids, and choosing a more expensive bid needs a written reason.
- Money is tracked in a double-entry ledger, and the supplier's settlement stays locked until the final inspection is approved.
- Buyers and suppliers never see each other's prices, and automated tests check this.

`Django` `Django Ninja` `Celery` `Redis` `PostgreSQL` `React`

### Postal route planner

Plans delivery rounds for managers and guides each courier on a phone.

<img src="assets/route-planner.png" alt="Route editor showing a numbered delivery round along a street grid, with settings for the courier and travel mode" width="100%">

<sub>A round of 176 stops in a made-up neighbourhood. The interface is in Persian.</sub>

- Routes follow the real street network, and dead ends are detected so that each alley is served in one visit.
- Managers compare a shortest route, clockwise and anticlockwise routes and the traditional order before assigning one.
- Couriers see the next stop and record each delivery. Records made offline are sent later with their original time.
- Managers follow progress live and see how closely each round kept to its route.

`FastAPI` `OR-Tools` `React` `Leaflet` `OpenStreetMap`

### Urban field-survey platform

A map-based system for surveying every land parcel in a city, from fieldwork to approval.

- Surveyors can download a project's maps, parcels and suggestions, then work without a connection.
- Aerial and drone imagery is used to suggest form values, which the surveyor confirms or corrects.
- Editors can split, merge and measure parcels on the map, and exchange data as KML, DXF, GeoJSON and Excel.
- A change to an approved record waits for a manager, with the old and new values side by side.
- Several organisations share one installation, and each sees only its own data.

`Django` `PostgreSQL` `React` `TypeScript` `MapLibre`

## Other projects

| Project | My part | What it does | Built with |
|---|---|---|---|
| Company ERP | Team member | Projects, attendance, letters, finance and tenders for a consulting company, with a self-hosted AI assistant | FastAPI, PostgreSQL, React |
| Corporate website | Team member | A company site whose content is edited in its own admin panel | Next.js, FastAPI, PostgreSQL |
| Land-surveying workspace | Sole developer | Property files, DXF and KML conversion, ground-distance correction, site plans and Word reports | FastAPI, React, Leaflet, ezdxf |
| Software agency website | Sole developer | A public site in English, Persian, Turkish and German | Next.js, TypeScript, Prisma |

## Research code

**[Forecast-Skill Thresholds for Behind-the-Meter Storage](https://github.com/sinampf/Forecast-Skill-Thresholds-for-Behind-the-Meter-Storage)**<br>
How accurate does a forecast have to be before a battery controller saves money? The code runs a predictive controller on measured solar, building and EV-charging data from UC San Diego and bills it under a real tariff. The paper is under review, with S. Alizadeh, K. Shirini and S. Samadi Gharehveran.<br>
`Python` `SciPy` `HiGHS`

**[Residential Load Forecasting with a Hybrid Residual-Attention Model](https://github.com/sinampf/Reducing-Phase-Lag-and-Noise-in-Residential-Load-Forecasting-with-a-Hybrid-Residual-Attention-Model)**<br>
A CNN, LSTM and self-attention network for short-term household electricity use, with the trained weights, predictions and figures.<br>
`PyTorch` `scikit-learn`

## Tools I use

**Backend:** Python, Django, FastAPI, PostgreSQL, Redis, Celery<br>
**Frontend:** TypeScript, React, Next.js, Tailwind CSS<br>
**Maps:** MapLibre, Leaflet, DXF and KML processing<br>
**Modelling:** PyTorch, scikit-learn, SciPy, OR-Tools
