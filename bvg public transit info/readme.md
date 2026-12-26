<p align="center"><img width="1464" height="260" alt="Screenshot_26-12-2026_63134_dashboard daguanno com" src="https://github.com/user-attachments/assets/67e4c19a-177d-434c-8b7c-16834c5b85f4" /></p>
The purpose of this script was to replicate a DAISY-Anzeiger on my Homepage dashboard. This script queries the VBB departure API for configured Berlin stops, classifies each service by subway or bus line, groups north‑bound and south‑bound departures, formats arrival times with emoji‑based clocks, and writes the result to a JSON file that can be served to a custom widget. The script persists the latest departures in `pubtrans.json` under the webroot.<br><br>

<p align="center"><img width="1920" height="1280" alt="16017613-b09d-407f-9b9e-5b19fce7365c" src="https://github.com/user-attachments/assets/5e26126e-4219-4dc0-9a8a-2c78e77d2a13" /></p>
The VBB data is publicly available through VBB at https://unternehmen.vbb.de/digitale-services/api and documentation for the REST API can be found here: https://v6.vbb.transport.rest

## Key design points

- **Stop configuration array** (`$stops`) defines which Berlin stops to monitor; each stop ID is fetched from the VBB API.  
- **Direction buckets** (`$busDirectionMap`) map bus destination keywords to north/south buckets, enabling directional filtering.  
- **`classifyDirection()`** function matches a direction string against keyword lists to assign a bucket.  
- **`formatTimeWithClock()`** converts ISO‑8601 arrival times into a 12‑hour clock with emoji indicators, including a warning emoji for delayed services.  
- **Subway logic** only keeps the first six U‑line entries per direction, ignoring bus data for U‑products.
- **Output is written to a JSON file** via `file_put_contents()`, with a simple `echo` confirmation.

## Requirements

| Component | Requirement |
|-----------|-------------|
| PHP | >= 8.3 (for `DateTime`, `json_encode`, `array_slice`) |
| HTTP access | Outbound `file_get_contents()` must be allowed; remote VBB API must be reachable |
| Filesystem | Write permission to `$outputFile` path (default `/path/to/your/public_html/pubtrans/pubtrans.json`) |
| API key / auth | None required for V6 VBB endpoint; stop IDs must be obtained from https://v6.vbb.transport.rest |

## Setup

1. **Install PHP** and ensure `allow_url_fopen` is enabled.
2. **Obtain stop IDs** for your desired stations from https://v6.vbb.transport.rest/getting-started.html and edit the `$stops` array in the script.  
3. **Set travel‑mode flags** (`$subway`, `$bus`, `$tram`) to `true`/`false` as needed.  
4. **Configure `$outputFile`** to a writable location inside your webroot (e.g., `pubtrans/pubtrans.json`).  
5. **Adjust `$duration`** (minutes ahead to fetch departures) and `$busDirectionMap` keywords to match local station layouts.  
6. **Run the script** manually or via a cron job: `php /path/to/pubtrans.php`.  
7. **Verify** that `pubtrans.json` is created and contains structured departure data.

> Fill in the actual output path and stop IDs suitable for your environment; these values are environment‑specific..

## Configuration reference

| Setting | Current value | Notes |
|---|---|---|
| `$stops` | `["Jakob Kaiser Platz" => "900018101"]` | Add or edit stop names and VBB stop IDs. |
| `$duration` | `30` | Minutes ahead to query departures; increase for broader view. |
| `$subway` | `"true"` | Set to `"false"` to exclude U‑line results. |
| `$bus` | `"true"` | Set to `"false"` to omit bus departures. |
| `$tram` | `"false"` | Set to `"true"` to include tram data (currently not classified). |
| `$outputFile` | `/path/to/your/public_html/pubtrans/pubtrans.json` | Path where JSON output is written; must be web‑accessible. |
| `$busDirectionMap` | See source `[1#3]` | Map north/south direction keywords; extend for additional stations. |

## Import & activation

1. **Clone or copy** `pubtrans.php` to your web server.  
2. **Edit the configuration section** (`$stops`, `$duration`, `$subway`/`$bus`/`$tram`, `$outputFile`).  
3. **Run once** manually: `php pubtrans.php`.  
4. **Check `pubtrans.json`** for correct structure and populated departures.  
5. **Set up a cron job** (e.g., every 5 minutes) to keep the data fresh:  */8 * * * * php /var/www/html/pubtrans/pubtrans.php >/dev/null 2>&1
6. **Update `services.yaml` and `custom.css`** with sample snippets from `services.yaml` and `custom.css` configuration files.

(Note: if `custom.css` does not exist in your `./homepage/config` directory, create it; reference https://gethomepage.dev/configs/custom-css-js/)
