<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Sina Mohammadpour Farshbaf. Maps, business platforms and energy forecasting" width="100%">
</picture>

I build business systems, process automation and websites for companies, mostly with Python and React and mostly for Persian-language, right-to-left use. I also do research on energy forecasting and battery storage.

**Contact:** [sinampf84@gmail.com](mailto:sinampf84@gmail.com) · [LinkedIn](https://www.linkedin.com/in/sina-mohammadpour-farshbaf-b59303298)

## Selected projects

I wrote these four systems on my own. The repositories are private, so I leave out company and product names. The system screenshots show sample data, with the interface translated into English where the original is Persian.

### Industrial marketplace

A platform that takes an industrial order from request to tender, inspection and settlement.

<img src="assets/marketplace.png" alt="Analytics page with request counts, response time, acceptance rate, a monthly chart and a funnel" width="100%">

<sub>The analytics page: requests, bids, tenders and the case funnel.</sub>

- Workflow steps are stored as data and checked by rules, so a process can change without rewriting the engine.
- A tender cannot be awarded below a minimum number of bids, and choosing a more expensive bid needs a written reason.
- Money is tracked in a double-entry ledger, and the supplier's settlement stays locked until the final inspection is approved.
- Buyers and suppliers never see each other's prices, and automated tests check this.

`Django` `Django Ninja` `Celery` `Redis` `PostgreSQL` `React`

### B2B tender platform

Takes an engineering company from a public tender notice to a submitted bid, a contract and its payments.

<img src="assets/tender-platform.png" alt="Tender workspace with seven steps, a fit score, a predicted chance to win and a task list with owners and deadlines" width="100%">

<sub>One tender in its seven-step workspace, with a fit score and a predicted chance to win.</sub>

- A radar collects public tender notices, and text is read from PDF, Word, Excel and scanned Persian documents.
- Each tender gets a fit score with reasons. Bidding against a "no-go" result needs a written justification.
- Similar past projects and suitable experts are suggested, each with the reason it was picked.
- Models trained on past results predict the chance to win, and everything runs on the company's own server.

`FastAPI` `SQLAlchemy` `React` `CatBoost` `scikit-learn` `Tesseract`

### Postal route planner

Plans delivery rounds for managers and guides each courier on a phone.

- Routes follow the real street network, and dead ends are detected so that each alley is served in one visit.
- Managers compare a shortest route, clockwise and anticlockwise routes and the traditional order before assigning one.
- Couriers see the next stop and record each delivery. Records made offline are sent later with their original time.
- Managers follow progress live and see how closely each round kept to its route.

`FastAPI` `OR-Tools` `React` `Leaflet` `OpenStreetMap`

### Urban field-survey platform

A map-based system for surveying every land parcel in a city, from fieldwork to approval.

<img src="assets/field-survey.jpg" alt="Aerial photo of a neighbourhood with land parcels coloured by review status, and a side panel where a reviewer approves one parcel" width="100%">

<sub>Reviewing one parcel in a sample district. Green is approved, yellow is waiting, blue needs changes, red is rejected. Parcels and records are made up. Aerial imagery © <a href="https://www.linz.govt.nz">LINZ</a>, <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>. Outlines are based on data © <a href="https://www.openstreetmap.org/copyright">OpenStreetMap contributors</a>, <a href="https://overturemaps.org">Overture Maps</a>.</sub>

- Surveyors can download a project's maps, parcels and suggestions, then work without a connection.
- Aerial and drone imagery is used to suggest form values, which the surveyor confirms or corrects.
- Editors can split, merge and measure parcels on the map, and exchange data as KML, DXF, GeoJSON and Excel.
- A change to an approved record waits for a manager, with the old and new values side by side.
- Several organisations share one installation, and each sees only its own data.

`Django` `PostgreSQL` `React` `TypeScript` `MapLibre`

## Other projects

<table>
<tr>
<td width="50%" valign="top">
<img src="assets/erp.png" alt="Project page with task progress, budget and a task list" width="100%"><br>
<b>Company ERP</b> · team project<br>
Projects, attendance, letters, finance and tenders for a consulting company, with a self-hosted AI assistant.<br>
<sub>FastAPI, PostgreSQL, React</sub>
</td>
<td width="50%" valign="top">
<img src="assets/land-surveying.png" alt="Site plan with side lengths and a UTM grid, ready to print" width="100%"><br>
<b>Land-surveying workspace</b> · sole developer<br>
Property files, DXF and KML conversion, ground-distance correction, site plans and Word reports.<br>
<sub>FastAPI, React, Leaflet, ezdxf</sub>
</td>
</tr>
<tr>
<td colspan="2" valign="top">
<img src="assets/corporate-website.jpg" alt="Home page section with photos of the industries served" width="49%"> <img src="assets/corporate-website-industries.jpg" alt="Industries page with a photo of a water treatment plant" width="49%"><br>
<b>Corporate website</b> · team project<br>
A site for an industrial company, with content edited in its own admin panel.<br>
<sub>Next.js, FastAPI, PostgreSQL</sub>
</td>
</tr>
<tr>
<td colspan="2" valign="top">
<img src="assets/agency-website.png" alt="Dark home page with a large headline" width="49%"> <img src="assets/agency-website-services.png" alt="Services page with cards" width="49%"><br>
<b>Software agency website</b> · sole developer<br>
A public site in English, Persian, Turkish and German.<br>
<sub>Next.js, TypeScript, Prisma</sub>
</td>
</tr>
</table>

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
