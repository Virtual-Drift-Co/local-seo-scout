---
name: google-maps-ranking
description: Checks where a business ranks on Google Maps and in the local pack (map pack) for a search such as "plumber" or "dentist near me", using the Local SEO Scout connector, and explains the result in plain terms: top 3 share, average position, weakest direction and the local competitors that outrank it. Use when someone asks where their business ranks on Google Maps, why it is not showing up in the map pack or in near me searches, how their Google Business Profile is doing in local results, or who their local competitors on Google Maps are. Not for website (organic) rankings, finding a local business to hire, or editing a Business Profile.
license: MIT
---

# Google Maps ranking checks with Local SEO Scout

Local SEO Scout checks the Google Maps results for one search from 40 points within 1.5 km of a business (10 km for one that travels to its customers), and reports how often the business shows in the top 3 (the local pack, or map pack), its average position, its weakest direction and the five competitors that do best. The map of all 40 points renders in a widget next to the text result.

## When it fits

- "Where does my business rank on Google Maps?"
- "Why am I not in the map pack for 'emergency plumber'?"
- "Who outranks me on Google Maps near my shop?"
- "Is my Google Business Profile showing up for near me searches?"
- An agency or marketer checking a client's local visibility for one search.

## When it does not fit

- **Website (organic) rankings**, such as "where does my site rank on Google for 'plumber Bristol'". The check covers Google Maps listings only, not web results.
- **Someone looking for a business to use**, such as "find me a plumber near me". The check measures a business's visibility; it is not a directory.
- **Editing a Google Business Profile** (hours, photos, categories, replies). The connector reads public results and changes nothing on Google.

In these cases the connector has nothing to add, and the answer is a short explanation of what it does cover.

## Running a check

The connector has three tools:

| Tool | What it does |
|---|---|
| `check_google_maps_ranking` | Runs (or reuses) a check for one business and one search. Takes the business name with its town or postcode and country, or a `place_id`, plus the search term. |
| `find_business` | Looks a business up by name and returns up to 5 listings with their `place_id`. Useful when a name is shared by several branches. |
| `get_google_maps_ranking` | Returns a check's result by `scan_id`, or its progress while it is still running. |

What a good check needs:

1. **The business.** Its name plus its town or postcode, and its country (GB, IE, US, CA, AU or NZ). If several listings match, or the only match is a looser one (a similar rather than exact name), the tool returns them without running a check, and the person confirms the right listing.
2. **One search term.** The words a customer types into Google Maps to find this kind of business:
   - Start from what the business is, as customers say it: "plumber", "dentist", "Indian restaurant", "wedding photographer". The business's main Google category is usually the right starting point.
   - Leave the town out. The check already searches from points around the business, so "plumber" is better than "plumber Bristol".
   - For a business with several services, the most valuable service is the best first check. Each check covers one search, so two or three focused checks say more than one vague one.
   - If the person names a search ("emergency plumber"), that search is the one to check.
3. **Whether it travels to customers.** A plumber, cleaner or mobile mechanic who goes out to customers is checked across 10 km with `service_area: true`; a shop, café or clinic that customers visit is checked across 1.5 km (the default). The conversation usually makes this clear; if not, it is worth asking.
4. **Patience for about 30 seconds.** A new check takes around half a minute. If it is still running when the tool returns, the result has `status: "running"` and a `scan_id`, and `get_google_maps_ranking` with that `scan_id` returns the finished result.

A check of the same business and search from the past 7 days is reused, so asking again returns the same result rather than a new one.

## Reading the result

| Field | What it means |
|---|---|
| `top3_share` | Share of the 40 points where the business is in Google's top 3. The top 3 is what most people see in the map pack, so this is the closest single figure to "do people nearby see me?" |
| `average_position` | Mean position across the points. 21 stands for "not in the top 20" (shown as 20+). |
| `weakest_direction` | The side (north, east, south or west) where it ranks worst, given only when that side averages outside the top 3. |
| `competitors` | The five businesses that do best across the points, each with its own top 3 share and average position. A name can be missing ("Unnamed listing") when it could not be looked up. |
| `map_image_url` | The map shown in the widget: each point coloured by position. |
| `saved_scan_url` | A link to the saved check on Local SEO Scout. |

Points worth knowing when explaining a result:

- **Distance matters most.** Rankings usually fade with distance from the business, so strong results in the middle and weaker ones at the edge are normal. A business that drops out of the top 3 a few hundred metres away has a small reach for that search.
- **A weak side often has a reason**: a competitor based on that side, a river or main road, or a different neighbourhood name people search with.
- **Competitors with a high top 3 share** are the ones to look at: their categories, review counts and how complete their profiles are.
- **One check is one search at one moment.** Results move day to day, and other searches can look quite different.

## Sensible next steps

Framed as things worth checking, not guarantees, since Google does not publish how it ranks listings:

- The business's primary Google category matches the search, and matches what the top competitors use.
- The profile is complete: hours, phone, website, services and description.
- Reviews keep coming in, and get replies.
- The name, address and phone number match on the website and on major directories.
- The website has a page about this service in this area.
- Checking two or three other searches the business cares about, to see whether the pattern holds.

## Limits

- Businesses in the UK, Ireland, the United States, Canada, Australia and New Zealand.
- One new check per business and search every 7 days; repeats return that check.
- Daily limits apply across all users. When a limit is reached, the tool says so in a message that can be passed on as it is.
- No sign-in is needed. The connector does not see the conversation, only the business and search it is asked to check.
