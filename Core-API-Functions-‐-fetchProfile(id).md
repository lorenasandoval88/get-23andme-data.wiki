# Function Reference

## fetchProfile(id)

Fetches the public profile metadata for a specific Personal Genome Project (PGP) participant.  
The result includes information about files shared by the participant, including 23andMe genotype datasets.

Profile data is cached in the browser's persistent storage using **IndexedDB via LocalForage**.

Cache key pattern: pgp:profile:<id>

### Why Caching is Used

Caching the profile provides several benefits:

- Reduces repeated network requests for the same participant profile
- Improves performance when viewing multiple participant datasets
- Allows previously viewed profiles to load instantly

### Cache Workflow

PGP Server
fetchProfile(id)
LocalForage Cache
(key: pgp:profile:<id>)
Application uses cached profile

### Type
`async`

### File
/src/js/data/get23_allUsers.js

Returns participant profile data as Promise<Object>, including file download link.

## Example
```javascript
const sdk = await import("https://lorenasandoval88.github.io/get-23andme-data/dist/sdk.mjs");

const profile = await sdk.fetchProfile("hu09B28E");

console.log(profile);

```
## Example Profile Output

```json
{
  "files": [
    {
      "name": "23andme data",
      "date": null,
      "data_type": "23andMe",
      "report_url": null,
      "file_source": "Participant",
      "download_url": "https://my.pgp-hms.org/user_file/download/4181",
      "description": ""
    }
  ],
  "google_survey_results": [],
  "state": null,
  "deceased": null,
  "hex": "hu09B28E",
  "zip": null,
  "confirmed_family_relations": [],
  "public_profile_url": "https://my.pgp-hms.org/profile/hu09B28E"
}
```