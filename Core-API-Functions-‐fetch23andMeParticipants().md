# Function Reference

## fetch23andMeParticipants()

Fetches the list of publicly available 23andMe participants from the Personal Genome Project (PGP)
and caches the data in the browser's persistent storage using IndexedDB via LocalForage. Cache key: pgp:23andme-allUsers

### Why Caching is Used

Caching the dataset provides several benefits:
-Reduces network requests to the PGP server
-Improves performance when loading participant lists
-Allows repeated queries without refetching the entire dataset

### Cache Workflow
```
PGP Server
│
▼
fetch23andMeParticipants()
│
▼
LocalForage Cache
(key: pgp:23andme-allUsers)
│
▼
Application uses cached dataset
```
### Type
`async`

Returns an array containing (~1,000) participant objects.

### File
/src/js/data/get23_allUsers.js

### Example

```javascript
const sdk = await import("https://lorenasandoval88.github.io/get-23andme-data/dist/sdk.mjs");

const participants = await sdk.fetch23andMeParticipants();

console.log(participants);

```
## Example Participants Output
```json
[
  {
    "dataType": "23andMe",
    "downloadUrl": "https://my.pgp-hms.org/user_file/download/4187",
    "id": "hu416394",
    "name": "23andMe",
    "profileUrl": "https://my.pgp-hms.org/profile/hu416394",
    "publishedDate": "2025-09-04",
    "source": "Participant"
  },
  {
    "dataType": "23andMe",
    "downloadUrl": "https://my.pgp-hms.org/user_file/download/4181",
    "id": "hu09B28E",
    "name": "23andme data",
    "profileUrl": "https://my.pgp-hms.org/profile/hu09B28E",
    "publishedDate": "2025-02-03",
    "source": "Participant"
  },
  {
    "dataType": "23andMe",
    "downloadUrl": "https://my.pgp-hms.org/user_file/download/4177",
    "id": "huD1C58F",
    "name": "ZM",
    "profileUrl": "https://my.pgp-hms.org/profile/huD1C58F",
    "publishedDate": "2024-11-09",
    "source": "Participant"
  }
]
```

