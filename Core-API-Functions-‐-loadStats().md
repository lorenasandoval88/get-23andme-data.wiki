# Function Reference 

## loadStats()

Retrieves summary statistics describing the number of publicly available genetic datasets hosted by the Personal Genome Project.

This function loads dataset statistics from the PGP statistics page and caches the results locally.

Cache key: pgp:stats

## Why Caching is Used

-Caching statistics provides several benefits:
-Prevents repeated scraping of the statistics page
-Improves loading speed for the application interface
-Reduces requests to the PGP server

### Cache Workflow

PGP Server
fetch23andMeParticipants()
LocalForage Cache
(key: pgp:23andme-allUsers)
Application uses cached dataset

### Type 
async 
Returns an array containing (~1,000) participant objects. ### File /src/js/data/get23_allUsers.js 

### Example
```javascript
const sdk = await import("https://lorenasandoval88.github.io/get-23andme-data/dist/sdk.mjs");

const stats = await sdk.loadStats();

console.log(stats);
```