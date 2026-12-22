# Local SEO Scout

Where does your business rank on Google Maps, and who is beating you? Local SEO Scout answers that inside Claude.

Name a business and the search a customer would type, such as "plumber" or "dentist near me". Local SEO Scout checks the Google Maps results for that search from 40 points within 1.5 km of the business (10 km for one that travels to its customers) and shows:

- **Top 3 share:** how often the business appears in the local pack (map pack) across those points
- **Average position** across all 40 points
- **Weakest direction:** the side of the area where it ranks worst
- **Top 5 local competitors**, with each one's top 3 share and average position
- **A map** of every point, coloured by position, right in the chat

The plugin pairs the Local SEO Scout connector with a skill that helps Claude pick a sensible search term from the business's category and town, read the result in plain language, and suggest practical things to check on the Google Business Profile.

It suits business owners, marketers and agencies asking why a business is not showing up in near me searches, or how far its Google Maps reach goes before local competitors take over.

## Good questions to ask

- Where does my business rank on Google Maps?
- Why am I not in the map pack for "emergency plumber"?
- Who outranks me on Google Maps near my shop?

## What it does not do

- Website (organic) rankings: it covers Google Maps listings only.
- Finding a business to hire: it measures a business's visibility, it is not a directory.
- Editing a Google Business Profile: it reads public results and changes nothing on Google.

## Details

- No sign-in needed. The connector receives only the business and search it is asked to check, never the conversation.
- Covers businesses in the UK, Ireland, the United States, Canada, Australia and New Zealand.
- A new check takes about 30 seconds. A check of the same business and search from the past 7 days is reused.
- Rankings come from Google's Places API, searched from each point. Local SEO Scout is not affiliated with or endorsed by Google.

## Contents

| Path | What it is |
|---|---|
| `.mcp.json` | The Local SEO Scout connector at `https://app.localseoscout.com/mcp` (HTTP, no authentication) |
| `skills/google-maps-ranking/SKILL.md` | How to run a check and explain the result |
| `assets/logo.png` | Listing icon |
| `gemini-extension.json` | The same connector as a Gemini CLI extension: `gemini extensions install https://github.com/Virtual-Drift-Co/local-seo-scout` |

## Links

- Website: https://localseoscout.com
- Documentation: https://localseoscout.com/help/claude/
- Support: https://localseoscout.com/support/
- Privacy policy: https://localseoscout.com/privacy/
- Terms: https://localseoscout.com/terms/

Local SEO Scout is a product of Virtual Drift Co Ltd, 94 Whiteladies Road, Bristol BS8 2QX (company no. 15830276).
