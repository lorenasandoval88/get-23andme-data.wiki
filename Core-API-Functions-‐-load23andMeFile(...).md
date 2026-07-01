## # Main Function

```js
load23andMeFile(path/url, id = null, cache = true, options = {})

// Default: no txt (smaller return)
const parsed = await load23andMeFile(url, id);

// Explicit: include txt
const parsedWithTxt = await load23andMeFile(path/url, id, true, { txt: true });

```

# Overall Purpose

This function loads a 23andMe raw genotype file from either:

- A browser-uploaded file
- A local/direct `.txt` path
- A remote PGP URL
- A remote `.zip`
- A PGP Arvados directory listing ending in `/_/`

It then parses the final TXT file using:

```js
parse23Txt(txt, filename or finalUrl)
```

and optionally stores the parsed result in browser cache using `localforage`.


## Inputs

- `path`: can be a `File`, `FileList`, file-like object, local path, or URL:
  - direct `.txt`
  - `.zip` (uses inner `.txt`)
  - `/_/` route (resolved to actual file URL)

- `id`: optional participant ID or cache ID.
- `cache`: defaults to `true`; if enabled, parsed data is stored and reused from `localforage`.
- `options` (`object`, default: `{}`):
  - `txt` (`boolean`, default: `false`)  
    When `true`, includes raw text content (`txt`) in the returned object.

# Caching Behavior

The helper function:

```js
cacheAndReturn(parsedData, cacheKeyValue, idValue)
```

does three things:

1. If caching is disabled, it immediately returns the parsed data.
2. If caching is enabled, it saves the parsed data into `localforage`.
3. It calls `limitStorage([idValue])` to manage local browser storage.

The cached object has this shape:

```js
{
  data: parsedData,
  cachedAt: Date.now()
}
```

So this function is designed for browser/client-side use, not just Cloud Run.

# File Upload Branch

The function first checks if `path` is:

- A browser `File`
- A file-like object with `.text()`
- A `FileList`

It detects this with:

```js
const isFileInstance = typeof File !== "undefined" && path instanceof File;
const isFileLikeObject = !!path && typeof path === "object" && typeof path.text === "function";
const isFileListLike = ...
```

If the input is a file, it:

1. Picks the first file if it is a `FileList`.
2. Checks that the filename contains a supported chip label using:

```js
assertSupportedGenomeVersionLabel(file.name, "upload file");
```

3. Creates a cache key.
4. Checks `localforage` for cached parsed data.
5. Reads the file text with:

```js
const txt = await file.text();
```

6. Parses it using:

```js
parse23Txt(txt, file.name)
```

7. Caches and returns the parsed result.

# String Path or URL Branch

If `path` is not a file object, the function requires it to be a string.

If not, it throws:

```js
throw new TypeError("load23andMeFile expects a path/URL string or a File/FileList object");
```

Then it tries to infer an `id` from the URL or path if no ID was provided.

It creates a cache key:

```js
const cacheKey = GET23_KEY_PREFIX + id;
```

If cache is enabled and data exists, it returns the cached parsed file instead of downloading again.

# Direct TXT or Local Path Behavior

The function detects:

```js
const isRemote = /^https?:\/\//.test(path);
const isTxtFile = path.toLowerCase().endsWith(".txt");
const isZipLike = path.toLowerCase().includes("pgp-hms.org") || path.toLowerCase().endsWith(".zip");
```

For a local file path or direct TXT that is not treated as PGP/ZIP-like, it:

1. Checks version label for local files.
2. Fetches the path.
3. Reads the response as text.
4. Parses it with `parse23Txt`.
5. Caches and returns it.

# Remote PGP / Proxy Behavior

For remote PGP URLs or ZIP-like URLs, the function uses multiple proxy candidates.

The proxy list includes:

- `cf-worker`
- `local-proxy`
- `allorigins`
- `corsproxy`
- `github-pages-proxy`

The main Cloudflare worker proxy is:

```text
https://lorena-api.lorenasandoval88.workers.dev/?url=
```

This is important because browser JavaScript often cannot directly fetch PGP/Arvados URLs due to CORS restrictions. The proxies help retrieve the file from the browser.

The function tries each candidate until one succeeds.

For each proxy, it:

1. Calls `fetch(candidate.url)`.
2. Checks `response.ok`.
3. Reads the `content-type`.
4. Tries to get the final resolved URL from:
   - `x-final-url`
   - `X-Final-URL`
   - `response.url`
5. Stores the successful response and final URL.

If all proxies fail, it throws:

```js
throw new Error(`All proxy candidates failed for ${path}: ${lastError?.message}`);
```

# Final URL Routing

After a proxy succeeds, the function routes by the final URL type.

It handles three major remote cases:

1. Direct `.txt`
2. Direct `.zip`
3. Directory listing ending in `/_/`

# Case 1: Direct TXT

If the final URL ends with `.txt`, the function:

1. Requires the URL to include `v3`, `v4`, or `v5`.
2. Reads the text.
3. Checks that it is not empty.
4. Parses it with `parse23Txt`.
5. Caches and returns the parsed result.

Code pattern:

```js
if (finalUrl.endsWith(".txt")) {
  assertSupportedGenomeVersionLabel(finalUrl, "href");
  const txt = await finalResponse.text();
  return cacheAndReturn(await parse23Txt(txt, finalUrl), cacheKey, id);
}
```

# Case 2: Direct ZIP

If the final URL ends with `.zip`, the function:

1. Reads the response as an `ArrayBuffer`.
2. Checks that the buffer is not empty.
3. Checks ZIP magic bytes:

```js
bytes[0] === 0x50 && bytes[1] === 0x4b
```

That means it checks for the `PK` ZIP signature.

It then:

1. Loads the ZIP using:

```js
JSZip.loadAsync(buffer)
```

2. Lists ZIP entries.
3. Finds the first inner `.txt` file whose name contains a supported genome version label:
   - `v3`
   - `v4`
   - `v5`
4. Extracts that TXT as a string.
5. Parses it using `parse23Txt`.
6. Caches and returns the parsed result.

This means ZIP files are not saved as ZIPs here. They are opened, and the inner 23andMe TXT file is extracted.

# Case 3: Directory Listing Ending in `/_/`

If the final URL ends with:

```text
/_/
```

the function treats it as an Arvados collection directory listing.

It:

1. Reads the HTML directory page.
2. Extracts all `href` values.
3. Looks for a preferred file.

The current preference is:

```js
hrefs.find(h => /\.zip$/i.test(h) && hasSupportedGenomeVersionLabel(h)) ||
hrefs.find(h => /\.txt$/i.test(h) && hasSupportedGenomeVersionLabel(h));
```

So it prefers:

1. Versioned `.zip`
2. Versioned `.txt`

Then it resolves the file URL relative to the directory URL:

```js
const resolvedFileUrl = new URL(preferredHref, finalUrl).href;
```

Then it fetches that nested file.

# Directory TXT Handling

If the resolved file is `.txt`, it:

1. Checks version label.
2. Reads text.
3. Checks not empty.
4. Parses with `parse23Txt`.
5. Caches and returns.

# Directory ZIP Handling

If the resolved file is `.zip`, it:

1. Reads the ZIP buffer.
2. Checks ZIP magic bytes.
3. Opens with `JSZip`.
4. Finds an inner `.txt` file with `v3`, `v4`, or `v5`.
5. Extracts the TXT.
6. Parses with `parse23Txt`.
7. Caches and returns.

# Unsupported File Behavior

If the function cannot classify the final URL as `.txt`, `.zip`, or `/_/`, it throws:

```js
throw new Error(`Unsupported final URL type from ${successSource}: ${finalUrl}`);
```

If a directory contains no versioned `.zip` or `.txt`, it throws:

```text
No .zip or .txt file containing v3, v4, or v5 found in directory listing
```

# What This Code Returns

The function returns whatever `parse23Txt()` returns.

Based on the earlier SDK design, that is likely something like:

```js
// Default: { txt: false } — omit txt
{
  url:      string,   // what parse23Txt used (inner .txt name for ZIPs, resolved URL for /_/)
  finalUrl: string,   // top-level fetched URL (the .zip URL, the /_/ resolved file, or the input path)
  filename: string,
  meta:     string,
  cols:     string[],
  dt:       string[][]
}

// With { txt: true } — also includes raw text
{ txt: string, url, finalUrl, filename, meta, cols, dt }
```

It returns parsed 23andMe genotype data, not just metadata.

# Important Difference from the Cloud Run Loader

This uploaded function is the browser/client-side strict loader.

It uses:

- `localforage`
- Browser `File`
- Browser upload handling
- CORS/proxy fallbacks
- Strict `v3/v4/v5` filename filtering
- `parse23Txt()`

The Cloud Run loader, `load23andMeFileCloud_unknwn()`, is different.

That one is more permissive and is meant for server-side processing.

It can classify non-23andMe files, return buffers for binary files, and attach fields like:

```js
valid23File
matchedLineValid23File
genomeBuild
matchedLineGenomeBuild
```

This uploaded `load23andMeFile()` function does not show those fields being added directly. It mostly downloads, extracts, validates by filename version, parses, and caches.

# Practical Summary

This function is for loading 23andMe data in the browser/app.

It:

- Accepts uploaded files or URLs.
- Uses cache to avoid repeated parsing.
- Validates filenames for `v3`, `v4`, or `v5`.
- Handles direct TXT.
- Handles ZIP by extracting the inner TXT.
- Handles Arvados `/_/` directory pages.
- Uses proxy fallbacks to avoid CORS problems.
- Parses the TXT into structured genotype data.
- Throws errors for unsupported, empty, inaccessible, or non-versioned files.

For the Cloud Run batch pipeline, use the cloud loader.

For the browser app or client-side notebook, this function makes sense.