# Function Reference

## fetch23andMeParticipants()

Fetches the list of publicly available 23andMe participants from the Personal Genome Project (PGP).

### Type
`async`

### Returns an array containing participant objects.
Promise<Array>

### File
/src/js/data/get23_allUsers.js

### Example

```javascript
const sdk = await import("https://lorenasandoval88.github.io/get-23andme-data/dist/sdk.mjs");

const participants = await sdk.fetch23andMeParticipants();

console.log(participants);

```

