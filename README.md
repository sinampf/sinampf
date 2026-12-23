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

These repositories are private, so product and client names are left out.

| System | What it does | Built with |
|---|---|---|
| Urban field-survey platform | Collects parcel surveys on a map and suggests form values from aerial imagery | Django, PostgreSQL, React, MapLibre |
| Land-surveying workspace | Manages property files, converts DXF and KML, and produces site plans and boundary descriptions | FastAPI, React, Leaflet, ezdxf |
| Postal route planner | Plans delivery rounds along real streets and gives each courier their own route on a phone | FastAPI, OR-Tools, React, Leaflet |
| Industrial marketplace | Connects buyers and suppliers, with payments held in escrow | Django Ninja, Celery, Redis, React |
| Company ERP (team project) | Covers projects, attendance, finance, correspondence and tenders | FastAPI, PostgreSQL, React |
| Agency website | Serves four languages, including right-to-left Persian | Next.js, TypeScript, Prisma |

## Tools I use

**Backend:** Python, Django, FastAPI, PostgreSQL, Redis, Celery<br>
**Frontend:** TypeScript, React, Next.js, Tailwind CSS<br>
**Maps:** MapLibre, Leaflet, DXF and KML processing<br>
**Modelling:** PyTorch, scikit-learn, SciPy, OR-Tools
