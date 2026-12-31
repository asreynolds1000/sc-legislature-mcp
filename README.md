# SC Legislature MCP: South Carolina bills, committees and hearing videos for AI assistants

- **What:** An MCP server with 18 tools over South Carolina legislative data: bills and sponsors (Open States), the scstatehouse.gov video archive of committee hearings and floor sessions, meeting schedules, the daily floor calendar, committees and member profiles, and a lookup from a street address to state and federal representatives.
- **For:** Anyone researching the SC General Assembly with Claude or another MCP client. Alex Reynolds builds and maintains it. Next steps are tracked privately.
- **Runs:** As a local stdio server from the `sc-legislature-mcp` npm package (`npx sc-legislature-mcp`). A change reaches users when a new version is published to npm. It needs a free Open States API key in the `OPEN_STATES_API_KEY` environment variable. Data comes live from scstatehouse.gov, the Open States API and Nominatim geocoding.
- **Status:** Live (2026-11-23). npm shows version 0.3.1. The last code change was 2026-11-03.

Working notes for agents: `CLAUDE.md`. It pairs with [sc-elections-mcp](https://github.com/asreynolds1000/sc-elections-mcp), which covers campaign finance and ethics disclosures.

Other legislative data services do not link to the committee hearing and floor session recordings. The video tools here return direct MP4 URLs from the statehouse archive.

## Tools

### Open States tools (representation and legislation)
| Tool | Description |
|------|-------------|
| `find_representatives` | Address to state and federal reps (SC Senate and House, US Senators and Representative). Returns `ocd_person_id` for bill lookups. |
| `search_bills` | Search SC bills by keyword, sponsor, subject, or date. |
| `get_bill` | Full bill detail: action history, sponsors, abstract. Accepts `S 330`, `H1234`, or an ocd-bill UUID. |
| `get_legislator_bills` | All bills sponsored by a legislator this session. Takes `ocd_person_id`. |
| `search_legislators` | Find SC state legislators by name, district, or chamber. |

### Video tools
| Tool | Description |
|------|-------------|
| `search_hearing_videos` | Search video archives by committee, date range, chamber. Returns direct MP4 URLs. |
| `get_hearing_video` | Get video URL and metadata for a specific meeting by key. |
| `get_committee_feed` | Get RSS/podcast feed URLs for committee hearing videos. |
| `get_video_schedule` | Today's and upcoming sessions with meeting keys, stream URLs, and download URLs. |
| `get_live_sessions` | Currently live-streaming sessions with HLS stream URLs. |

### Schedule and activity tools
| Tool | Description |
|------|-------------|
| `get_meetings` | Committee meeting schedule with agendas, bills, times, rooms. |
| `get_status_activity` | Bill actions in a date range, for "what happened this week." |
| `get_calendar` | Daily floor calendar: bills scheduled for debate. |
| `get_new_introductions` | Newly filed bills by date. |

### Committee and member tools
| Tool | Description |
|------|-------------|
| `list_committees` | Standing committees with members, chairs, contact info. |
| `get_member_detail` | Legislator profile: contact, photo, bio, committees, district map. |
| `find_legislator_by_address` | Find SC state legislators by address (returns SC member codes for `get_member_detail`). |
| `get_county_delegation` | County delegation roster (all state legislators for a county). |

## Installation

Claude Code:

```bash
claude mcp add sc-legislature-mcp --env OPEN_STATES_API_KEY=your_key -- npx sc-legislature-mcp
```

Or install the package globally:

```bash
npm install -g sc-legislature-mcp
```

Requires **Node.js 22.12 or later**.

## Configuration

**Required:**
- `OPEN_STATES_API_KEY`: a free API key from [openstates.org/api/register/](https://openstates.org/api/register/). The free tier allows 500 requests a day and 1 request a second.

**Optional:**
- `SC_LEGISLATURE_USER_AGENT`: a custom User-Agent string for scstatehouse.gov requests.

## Rate limiting

- **scstatehouse.gov**: 1 request a second with exponential backoff retries. Responses are cached in memory.
- **Open States API**: 1 request a second, 500 a day. Legislators are cached 7 days and bills 6 hours.
- **Nominatim geocoding** (used by `find_representatives`): 1 request a second. Addresses are cached 30 days.

## Known issues

Open States sometimes returns an empty cosponsor list for a bill that has cosponsors (seen on H 4397 on 2026-11-03). For cosponsors, check the bill page on scstatehouse.gov.

## Development

```bash
npm install
npm run dev      # Start with tsx
npm test         # Run tests
npm run build    # Compile TypeScript
```

## License

MIT
