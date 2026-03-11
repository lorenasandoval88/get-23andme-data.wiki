# Function Reference

## fetch23andMeParticipants()

Retrieves the JSON profile for a specific participant in PGP. 

### Type
`async`

### File
/src/js/data/get23_allUsers.js

Returns participant profile data as Promise<Object>, including file download link.

## Example
```javascript
const sdk = await import("https://lorenasandoval88.github.io/get-23andme-data/dist/sdk.mjs");

const profile = await fetchProfile("hu09B28E");

console.log(profile);
```
