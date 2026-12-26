<p align="center"><img width="500" height="389" alt="Screenshot 2026-02-06 050949" src="https://github.com/user-attachments/assets/3aae17f4-dba1-4037-b905-d02dc77c6005" /></p>
This PHP script pulls the current moon phase, sunset, and sunrise from the WeatherAPI astronomy endpoint, maps the phase to an emoji, and writes a compact JSON payload to a file in the web root. The core invariant is that, when the API call succeeds and the expected `astronomy.astro` block is present, the output file `moonphase.json` always contains the fields `moon_phase`, `sunset`, `sunrise`, and a link to the service. State is persisted to the file `/path/to/your/public_html/moonphase.json` so downstream widgets or dashboards can fetch it without further network calls.

## Key design points
- **API key configuration.** The WeatherAPI key is injected via `$apiKey` . 
- **URL construction.** Request URL built with the key and a location placeholder `[state, country]` . 
- **HTTP fetch.** `file_get_contents($url)` retrieves the astronomy JSON; failure causes an early exit . 
- **Data parsing.** `json_decode($response, true)` converts the response; the script validates the presence of `$data['astronomy']['astro']` . 
- **Moon phase mapping.** Icon emoji selected from `$icons` array based on `$astro['moon_phase']` . 
- **State persistence.** Result JSON written to `/path/to/your/public_html/moonphase.json` via `file_put_contents` .

## Requirements
| Component | Requirement |
|---|---|
| PHP | >= 8.3 (provides `file_get_contents`, `json_decode`) |
| WeatherAPI key | Must be placed in `$apiKey`; redacted as `REDACTED` |
| Network | Outbound HTTPS to `api.weatherapi.com` |
| Output directory | Path `/path/to/your/public_html/moonphase.json` must be writable |

Fill in the actual API key, location `[state, country]`, and output path for your deployment.

## Setup

### 1. State store
The script uses a **file‑based state store**: 
- **File:** `moonphase.json` placed in the web root. 
- **Columns (keys):** `moon_phase` (string), `sunset` (string), `sunrise` (string), `link` (URL). 
- **Seed row:** Created on first successful run; subsequent runs overwrite the same file.

### 2. Credentials
| Credential | Type | Used by |
|---|---|---|
| WeatherAPI key | API key (secret) | the script’s `$apiKey` variable |

Replace `[insert your weatherapi.com key here]` with your actual key.

### 3. Remote/external targets
| Target | Command | Expected success signal |
|---|---|---|
| WeatherAPI astronomy endpoint | `file_get_contents($url)` | `$response !== FALSE` **and** `isset($data['astronomy']['astro'])`r|

## Configuration reference
| Setting | Current value | Notes |
|---|---|---|
| `$apiKey` | `REDACTED` (placeholder `[insert your weatherapi.com key here]`) | Replace with a valid WeatherAPI key; keep secret out of version control. |
| `$url` location query | `auto:[state, country]` | Set `[state, country]` to the desired geographic location. |
| output path | `/path/to/your/public_html/moonphase.json` | Adjust to a directory writable by the PHP process. |

## Import & activation
1. Obtain a WeatherAPI key from <https://weatherapi.com/>. 
2. Replace the placeholder in `$apiKey` with the key (keep it out of version control). 
3. Set the location in the URL query (`$url`) to the desired `[state, country]`. 
4. Adjust the output path `/path/to/your/public_html/moonphase.json` to a directory writable by the PHP process. 
5. Ensure the web server has PHP enabled and can make outbound HTTPS requests. 
6. Run the script manually or schedule it via cron, e.g. `0 1 * * * /usr/bin/php /path/to/moonphase.php`. 
7. Verify that `moonphase.json` is created with the expected fields (`moon_phase`, `sunset`, `sunrise`, `link`).
8. **Update `services.yaml`** with the sample snippet from `services.yaml`. Adjust as necessary to your locale.
