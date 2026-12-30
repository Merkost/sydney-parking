# Sydney street parking map, with an MCP server

**[Parkawhile](https://parkawhile.app/)** is a free map of street parking in Sydney, Australia. It shows how long you can stay, what the meter costs and which streets are free, for the day and the hour you arrive. No account, no key.

- **For drivers:** [open the map](https://parkawhile.app/map), or get the free app for iPhone [on the App Store](https://apps.apple.com/app/id6852917853)
- **For a website:** [a link or a button](https://parkawhile.app/parking/clinics-and-venues/) that opens the map around your address
- **For ChatGPT, Claude and other assistants:** `https://parkawhile.app/mcp`

<p>
  <img src="images/streets-for-two-hours.png" width="270" alt="The map at Bondi Beach for a stay of two hours: kerbs with a meter in blue, free ones in green, and a list of the closest streets.">
  <img src="images/until-when.png" width="270" alt="One street: park until 3 pm, 4 hours at most, about $49.60 for 4 hours at the meter, with its sign.">
</p>

## Ask it from your assistant

The server speaks the [Model Context Protocol](https://modelcontextprotocol.io) over HTTP. It only reads, and needs no sign-in.

**Claude** (web and apps): Settings, Connectors, **Add custom connector**, and enter `https://parkawhile.app/mcp`.

**Claude Code:**

```bash
claude mcp add --transport http parkawhile https://parkawhile.app/mcp
```

**VS Code**, in `.vscode/mcp.json`:

```json
{ "servers": { "parkawhile": { "type": "http", "url": "https://parkawhile.app/mcp" } } }
```

**Cursor**, in `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "parkawhile": { "url": "https://parkawhile.app/mcp" } } }
```

**ChatGPT** and more: [how to add it, step by step](https://parkawhile.app/parking/chatgpt-and-claude/).

### What it can answer

| Tool | A question for it |
| --- | --- |
| `find_sydney_street_parking` | Where can I park near Bondi Beach on Sunday for three hours? |
| `check_sydney_parking_rules` | Can I leave the car on Hall Street in Bondi Beach on Saturday morning? |
| `read_nsw_parking_sign` | The sign says “2P Ticket 8.30am–6pm Mon–Fri”. Can I stay from 5 pm until 9 am? |
| `find_sydney_special_bays` | Is there a loading zone near Town Hall Station? Or a charger, a taxi rank, a car share bay? |
| `get_sydney_parking_guide` | What does a fine for a loading zone cost? |

### An answer

> **24 streets for 2 h near Bondi Beach, within 500 m, 12 with no charge.**
> Sunday 10 January 2027, 10 am to 12 pm.
>
> - Queen Elizabeth Drive (closest): 4P meter. Right here, about $24.80. Paid hours until 7 pm
> - Jaques Avenue: 2P meter. 2 min walk, east side, can stay until 12 pm. Paid hours until 10 pm
> - …

### No MCP? A plain link works too

Any program that can open a web page can ask:

```bash
curl "https://parkawhile.app/ask?near=Bondi+Beach&date=2027-01-10&arrive=10:00&stay_minutes=120"
```

## What it knows, and what it can’t know

- The records are most complete in Bondi Beach, Bondi Junction, Bondi, North Bondi, Bronte, Tamarama, Queens Park, Waverley, Manly, Parramatta, Glebe and Burwood. Elsewhere only some streets are on record.
- A street without a record can still have a limit.
- `read_nsw_parking_sign` works for signs in all of New South Wales.
- Prices are estimates from the fee guides of the councils.
- It can’t tell whether a space is empty.
- **The sign on the street always wins.**

## Guides

Each one names its official sources and the day they were read.

- [New Year’s Eve 2026: road closures and parking](https://parkawhile.app/parking/new-years-eve/)
- [Free parking in Sydney](https://parkawhile.app/parking/free/)
- [What a parking meter costs, council by council](https://parkawhile.app/parking/meter-prices/)
- [What NSW parking signs mean](https://parkawhile.app/parking/signs/)
- [Parking on public holidays](https://parkawhile.app/parking/public-holidays/)
- [Parking fines in NSW](https://parkawhile.app/parking/fines/)
- [All guides](https://parkawhile.app/parking/guides/) and [all suburbs](https://parkawhile.app/parking/)

## Where the records come from

Councils, Transport for NSW, [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, and signs that drivers photographed. The full list, with dates and licences: [sources](https://parkawhile.app/parking/records/#sources).

## About this repository

This page describes the map and its server. The code of the site isn’t here. Parkawhile is an independent community project, and no council or government agency runs or endorses it.

- Something is wrong or missing: [open an issue](../../issues) or write to [hello@parkawhile.app](mailto:hello@parkawhile.app)
- [Privacy](https://parkawhile.app/support/#privacy)
