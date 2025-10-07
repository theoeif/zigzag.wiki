## Prerequisites

* ***Python >=3.9, <3.11*** 
* Node.js (Install: [https://nodejs.org/en/download](https://nodejs.org/en/download))
* OS: Windows/macOS

---

## Backend (Django)

```bash
cd BACKEND
uv sync
```

## Frontend

Prerequisites: 

Duplicate `FRONTEND/zigzag/src/config.example.js` rename it with `FRONTEND/zigzag/src/config.js` (to have it ignored by `git`) and replace the following fields with your proper API key :

```bash
export const OPEN_CAGE_API_KEY = "geocoding api OpenCage" (gratuit);
export const OPENCAGE_SEARCH_TOKEN = "Location autosuggest OpenCage" (payant);
export const MAPTILER_API_KEY = "https://cloud.maptiler.com/ vector style" (gratuit);
```

Setup:

```bash
cd FRONTEND/zigzag
npm install --legacy-peer-deps
```