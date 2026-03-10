Welcome to the get-23andme-data wiki!

get-23andme-data is a web-based demonstration tool that retrieves and visualizes publicly available 23andMe genetic data from the Personal Genome Project (PGP). The project showcases participant profiles and summary statistics derived from open genomic datasets, illustrating how consumer genetic testing data can be accessed, processed, and explored for research or educational purposes. It is intended as a proof of concept for working with direct-to-consumer genotyping data rather than a clinical or diagnostic application.

# Workflow Overview

The SDK follows this workflow when loading participant/profile and statistics data:

### Step 1 — Check Local Browser Cache
The SDK first checks **LocalForage storage** for previously cached data:
- all users cache (`pgp:23andme-allUsers`)
- profile cache (`pgp:profile:<id>`)
- stats cache (`pgp:23andme-stats`)

### Step 2 — Validate Cache Age
If cached data exists and is **less than 3 months old**, it is used immediately.

### Step 3 — Fetch From PGP Sources
If cache is missing or outdated, the SDK fetches from fallback sources in order (for resilience):
- Cloudflare Worker proxy
- local proxy (`http://localhost:3000`)
- public proxy fallbacks (e.g., AllOrigins / corsproxy)
- direct PGP-backed endpoints where applicable

### Step 4 — Compute Summary Information
The SDK computes and surfaces summary information including:
- total datasets / participants / positions (stats view)
- first 10 unique 23andMe participants for profile display
- cache vs fetched source status per data type

### Step 5 — Cache Results
Retrieved participants, profiles, and statistics are stored locally using **LocalForage** for faster subsequent loads.

### Step 6 — Render Statistics and Visualizations
If used in a UI environment, the SDK can render:
- participant profile table
- source/status summaries
- bar chart visualization for PGP statistics (Plotly)

---
