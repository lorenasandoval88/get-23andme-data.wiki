# Function Reference 

## loadStats()

Retrieves summary statistics describing the number of publicly available genetic datasets hosted by the Personal Genome Project.
This function loads dataset statistics from the PGP statistics page and caches the results locally.

Cache key:  pgp:stats

### Why Caching is Used Caching the dataset provides several benefits: 

-Prevents repeated scraping of the statistics page
-Improves loading speed for the application interface
-Reduces requests to the PGP server

### Cache Workflow

PGP Server
loadStats()
LocalForage Cache
(key: pgp:stats)
Application uses cached statistics

### Type 
async 
Returns a statistics object describing the number of available genetic datasets. 

### File 
/src/js/get23_loadStats.js

### Example

```javascript
const sdk = await import("https://lorenasandoval88.github.io/get-23andme-data/dist/sdk.mjs");

const stats = await sdk.loadStats();

console.log(stats);
```

### Example Output

```json
{
  "dataType": "genetic data - 23andMe (e.g., exome or genotyping data)",
  "datasets": 1080,
  "participants": 1080,
  "positions": "922k"
}