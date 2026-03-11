# Core API Functions

This page documents the primary public API functions available in the **get-23andme-data** toolkit.  
These functions allow applications to retrieve publicly available participant information and dataset statistics.

---

# Overview

The core API provides functions to:

- Retrieve the list of publicly available 23andMe participants
- Fetch individual participant profile data
- Access dataset statistics
- Determine whether data was retrieved from cache or network sources

All functions are available through the public SDK entry point.

---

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

