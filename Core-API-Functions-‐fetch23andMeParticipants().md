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
import { fetch23andMeParticipants } from "./sdk.js";

const participants = await fetch23andMeParticipants();
console.log(participants);
```

