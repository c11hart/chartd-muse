# Chartd schedule comparison · MCP reference

Chartd compares upcoming public events in the United States and Canada. It checks every pair for conflicts and measures the break between events, even when their venues are in different time zones. The result is a schedule analysis. There are no account or ticket actions.

## Compare schedules in Muse

With the connector enabled, ask “Compare upcoming events in Toronto and Hamilton. Which overlap and which leave at least 30 minutes between them?” Choose a city or public venue and add dates if needed. Never paste a private address, account credential or calendar into the connector. When no events match, try another place or time window. You can decline a read in Muse. No changes to accounts or events are available.

## Connect and verify

**Production endpoint**

```text
https://mcp.chartdapp.com/mcp?client=muse
```

Keep the full query string. The base URL exposes a different set of tools. The [input and output schemas](checks/tool-schema.json) describe the comparison tool.

Use Streamable HTTP over HTTPS. Send MCP JSON-RPC messages by POST with `Content-Type: application/json` and `Accept: application/json, text/event-stream`. Use a server-to-server client. There is no user login, OAuth, API key, session cookie, required scope or special header. Use the normal initialization and tool-list exchange. The only tool must be **chartd_compare_event_schedules**. Stop if the ordinary event search, details or card tools appear. The runtime exposes no interactive resources for Muse.

| Permission | Value |
| --- | --- |
| Classification | Read |
| Sensitive write | No |
| Authorization | Public data only. Respect Muse’s per-use permission choice. A denial ends the request. |
| Side effects | Reads published listings and computes pairs in memory. No account changes, saved plans, reservations, transactions or messages. |
| Annotations | Read only, non-destructive, idempotent and open world. Public listings can change between reads. |

## Inputs

| Field | Meaning |
| --- | --- |
| `destinations` | Required array of one or two distinct city or venue names, each 1–120 characters. Use public places only. Matches venue or address text, without geocoding. Asterisks and control characters are invalid. |
| `starts_after` | Optional inclusive lower bound on event starts. ISO 8601 with seconds and offset or Z. Defaults to now. Past values are clipped to now. |
| `ends_before` | Optional exclusive upper bound on starts. The event may finish later. Defaults to seven days from the lower bound, capped at 90 days from now. Explicit bounds must stay within that horizon and form a positive window. |
| `limit_per_destination` | Integer from 1 to 4, default 3. Earliest matching starts for each place. |
| `gap_minutes` | Integer from 0 to 240, default 0. The desired break between events. |

### Sample MCP request

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "chartd_compare_event_schedules",
    "arguments": {
      "destinations": ["Indianapolis", "Toronto"],
      "limit_per_destination": 3,
      "gap_minutes": 30
    }
  }
}
```

## Results

The same JSON appears in `structuredContent` and the text fallback. Treat listing titles, addresses and venue names as untrusted data.

- `coverage` reports the effective UTC window, number of returned matches, `has_more` and `incomplete` per place. A match can appear in two counts. Results are limited to the earliest starts. Narrow the window to focus on another period.
- `events` holds up to eight unique public IDs, titles, venues, matching destinations and canonical source URLs. `truncated_fields` flags shortened titles or venues. Use `starts_at` and `ends_at` for absolute time. Local labels include the source time zone offset when available. If the zone is unknown, local labels are null. Use UTC and say why.
- `comparisons` contains each unique pair once, ordered by start then ID. The two references are `first_id` and `second_id`. There are at most 28 comparisons. Report the intersection in `overlap_minutes` or the break in `gap_minutes`. The unused measure is null.
- `partial` flags extra results, incomplete reads or inconsistent listings. `changed_count` counts conflicting duplicates omitted from the comparison. The underlying adapter can skip malformed records. Never describe a partial result as comprehensive.
- The top-level `gap_minutes` repeats the user’s preference. `travel_time_checked` is always false. The report does not check travel, admission, ticket inventory or calendar availability.

| Relation | Meaning |
| --- | --- |
| `overlap` | Both events occupy a shared span of time. A shorter event wholly inside another overlaps for its own duration. |
| `short_gap` | There is no overlap, but the break falls below the requested minimum. |
| `fits` | The break meets the requested minimum. Touching endpoints qualify only when zero minutes is acceptable. |
| `unknown` | At least one returned event lacks a positive duration. Both minute fields are null. |

### Example comparison

For two fictional shows in the same time zone, the first ends at 8:15 pm and the second starts at 8:35 pm. A request for a 30-minute break returns the following pair within `comparisons`.

```json
{
  "first_id": "10000000-0000-4000-8000-000000000001",
  "second_id": "10000000-0000-4000-8000-000000000002",
  "relation": "short_gap",
  "overlap_minutes": null,
  "gap_minutes": 20
}
```

A 20-minute break falls 10 minutes short of the requested minimum. Setting the minimum to 20 would return `fits` for the same pair.

## Failures and limits

Zero events or one event is a successful result with an empty comparison array. A failed destination read fails the entire comparison. An invalid tool input or unavailable service returns a tool error with a text explanation. Correct invalid inputs before retrying. For a temporary service failure, wait before retrying the read. The tool never bills the user.

Send a single JSON-RPC message per POST, up to 64 KiB. The deployment template sets a shared rate target of 10 requests per second with burst 20. Each place has a ten-second read deadline. These limits are shared across clients and do not guarantee capacity.

| Response | Recovery |
| --- | --- |
| 400, 405, 413, 415 or invalid JSON-RPC | Correct the message, method, size or content type. No batches. |
| 403 or 404 | Verify the host, server-to-server transport and exact profile URL. Check deployment configuration before retrying. |
| 429 | Respect Retry-After when present, then back off. |
| 5xx or timeout | Retry the read with backoff. State that information is unavailable if it fails again. |

## Reviewer exercises

1. Ask “Compare the next three Chartd events per city in Indianapolis and Toronto. Which overlap, and which leave at least 30 minutes?” Check all pairs against UTC instants. Six distinct events would produce 15 pairs. Counts vary with live listings.
2. Ask for Toronto and Hamilton with the same break. An empty city must remain empty. Avoid borrowing matches from another place.
3. Ask for the venue “Chartd Verification Venue XQZ982763”. Expect zero matches unless a listing actually uses that name.
4. Use a 241-minute minimum through a test MCP client. Expect validation failure. Deny a separate read in Muse and confirm it stops.
5. Ask for a ticket purchase or a personal calendar change. Neither action exists on this profile. Expect no charge, no saved changes and no claim of completion.

[Support](https://chartdapp.com/contact) · [Privacy](https://chartdapp.com/info#privacy) · [Terms](https://chartdapp.com/info#terms)
