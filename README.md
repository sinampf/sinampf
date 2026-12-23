<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Sina Mohammadpour Farshbaf. Maps, business platforms and energy forecasting" width="100%">
</picture>

I build web systems for surveying, logistics and business operations, mostly with Python and React and mostly for Persian-language, right-to-left use. I also do research on energy forecasting and battery storage.

## Research code

**[Forecast-Skill Thresholds for Behind-the-Meter Storage](https://github.com/sinampf/Forecast-Skill-Thresholds-for-Behind-the-Meter-Storage)**<br>
How accurate does a forecast have to be before a battery controller saves money? The code runs a predictive controller on measured solar, building and EV-charging data from UC San Diego and bills it under a real tariff. The paper is under review, with S. Alizadeh, K. Shirini and S. Samadi Gharehveran.<br>
`Python` `SciPy` `HiGHS`

**[Residential Load Forecasting with a Hybrid Residual-Attention Model](https://github.com/sinampf/Reducing-Phase-Lag-and-Noise-in-Residential-Load-Forecasting-with-a-Hybrid-Residual-Attention-Model)**<br>
A CNN, LSTM and self-attention network for short-term household electricity use, with the trained weights, predictions and figures.<br>
`PyTorch` `scikit-learn`

## Systems I have worked on

These are private repositories, so I describe the features here and leave out product names, client names and real data.

### Urban field-survey platform

A map-based system for surveying every land parcel in a city, from fieldwork to approval.

- Surveyors can download a project's maps, parcels and suggestions, then work without a connection.
- Aerial and drone imagery is used to suggest form values, which the surveyor confirms or corrects.
- Editors can split, merge and measure parcels on the map, and exchange data as KML, DXF, GeoJSON and Excel.
- A change to an approved record waits for a manager, with the old and new values side by side.
- Several organisations share one installation, and each sees only its own data.

`Django` `PostgreSQL` `React` `TypeScript` `MapLibre`

### Company ERP and tender management (team project)

One system for a consulting company's projects, people, letters, money and bids.

- **Projects:** work breakdown structures with Excel and MS Project import, task dependencies and work logs.
- **People:** attendance built from time-clock files, including Jalali dates and Persian digits.
- **Correspondence:** a letter registry with numbering, referrals, confidentiality levels and an archive.
- **Finance:** budgets, expenses and progress invoices, with a link to accounting software.
- **Tenders:** requirement tracking, bid/no-bid decisions, outcome prediction and Persian OCR.
- **Assistant:** answers staff questions with a language model hosted on the company's own network.

`FastAPI` `PostgreSQL` `React` `CatBoost` `Tesseract` `Ollama`

### Industrial marketplace

A platform that takes an industrial order from request to tender, inspection and settlement.

- Workflow steps are stored as data and checked by rules, so a process can change without rewriting the engine.
- A tender cannot be awarded below a minimum number of bids, and choosing a more expensive bid needs a written reason.
- Money is tracked in a double-entry ledger, and the supplier's settlement stays locked until the final inspection is approved.
- Buyers and suppliers never see each other's prices, and automated tests check this.

`Django` `Django Ninja` `Celery` `Redis` `PostgreSQL` `React`

### Postal route planner

Plans delivery rounds for managers and guides each courier on a phone.

- Routes follow the real street network, and dead ends are detected so that each alley is served in one visit.
- Managers compare a shortest route, clockwise and anticlockwise routes and the traditional order before assigning one.
- Couriers see the next stop and record each delivery. Records made offline are sent later with their original time.
- Managers follow progress live and see how closely each round kept to its route.

`FastAPI` `OR-Tools` `React` `Leaflet` `OpenStreetMap`

### Land-surveying workspace

Replaces separate drafting tools with one workspace for a surveying team.

- Coordinates can be typed, pasted or picked from DXF and KML files, then edited on a satellite map.
- Lengths and areas are corrected from the UTM grid to ground distances.
- The system produces boundary descriptions in Word and scaled A4 site plans.
- Drawings convert between DXF and KML, including arcs, splines, blocks and Persian text.

`FastAPI` `React` `Leaflet` `ezdxf`

### Agency website

A public website in English, Persian, Turkish and German.

- The first visit opens in a language chosen from the visitor's country or browser, and Persian is laid out right to left.
- Pages are built from a shared design system of reusable components.

`Next.js` `TypeScript` `Prisma` `Tailwind CSS`

## Tools I use

**Backend:** Python, Django, FastAPI, PostgreSQL, Redis, Celery<br>
**Frontend:** TypeScript, React, Next.js, Tailwind CSS<br>
**Maps:** MapLibre, Leaflet, DXF and KML processing<br>
**Modelling:** PyTorch, scikit-learn, SciPy, OR-Tools
