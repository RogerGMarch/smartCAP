# SmartCAP

**Finalist at the Sahlgrenska Global Health Hackathon 2025 (Barcelona).**

Live demo: **[smart-cap.vercel.app](https://smart-cap.vercel.app)**

Primary-care centres (CAPs) in Barcelona can get saturated without warning, and the people hit hardest are often elderly patients who can't easily go elsewhere. SmartCAP is a prototype digital twin of the city's CAP network: a map that shows how busy each centre is and how reachable it is on foot.

## What it does

- Maps around 140 primary-care centres in Barcelona.
- Colour-codes each centre by occupancy (green below 50%, yellow below 75%, red above) and shows an estimated wait time.
- Click a centre to see its **5-minute walking isochrone**, i.e. the area of the city that can reach it quickly.
- Search and browse centres from a sidebar with address and contact details.

During the hackathon, occupancy and wait times were **simulated**. The aim was to show what the tool would look like once fed with real-time data from the health system. This repository contains the web front end. The outbreak-detection dashboard built with the team (R Shiny) is not included here.

## Stack

- **Next.js 15**, React 19, Tailwind CSS
- **Mapbox GL JS** for the map
- **OpenRouteService** for precomputed walking isochrones (`public/data/isochrones.geojson`)
- Facility data in `public/data/caps_final.csv`

## Run locally

```bash
npm install
npm run dev
```

Then open http://localhost:3000.
