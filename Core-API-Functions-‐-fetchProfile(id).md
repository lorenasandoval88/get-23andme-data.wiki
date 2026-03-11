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