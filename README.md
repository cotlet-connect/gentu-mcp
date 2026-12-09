# Gentu API integration and MCP server: connect Gentu to ChatGPT, Claude and any AI agent

**Gentu API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Gentu account.** Gentu has no official MCP server and no ChatGPT or Claude app; its API is open only to approved Marketplace partners (checked 26 Nov 2026). Cotlet.dev connects your own signed-in Gentu account to any AI agent, so you ask in plain words and the AI helps you chase expiring GP referrals, rejected Medicare and DVA claims and unlinked results.

## What you can ask

> Which patients booked in the next 4 weeks have a GP referral that has expired or expires before the visit? Draft a request to each GP.

> List unlinked letters and results older than 2 days and suggest the patient each one belongs to.

> Which Medicare, DVA or fund claims were rejected or are still unpaid this month? Show the rejection reason for each.

> Summarise today's Banking report by payment type so I can match it to the bank deposit.

> A slot opened on Friday at 9am. Who on the waitlist can take it? Draft an SMS to the first two.

## What specialist practice managers and owners ask their AI to do in Gentu

From specialist practice managers and owners' posts on Reddit, forums, review sites and the Gentu help center (checked 26 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Referrals expiring before the next visit | "Which patients booked in the next 4 weeks have a GP referral that has expired or expires before the visit? Draft a request to each GP." | Weekly |
| Unlinked letters and results | "List unlinked letters and results older than 2 days and suggest the patient each one belongs to." | Daily |
| Rejected Medicare and DVA claims | "Which Medicare, DVA or fund claims were rejected or are still unpaid this month? Show the rejection reason for each." | Weekly |
| Daily banking check | "Summarise today's Banking report by payment type so I can match it to the bank deposit." | Daily |
| Bring patients forward from the waitlist | "A slot opened on Friday at 9am. Who on the waitlist can take it? Draft an SMS to the first two." | When you ask |
| Letters not yet sent to referring GPs | "Which consult letters from last week are still drafts or not sent to the referring GP?" | Weekly |
| Failed SMS reminders | "Which SMS reminders failed this week? List patient and appointment so we can call them." | Weekly |
| Patient and referrer lists to a sheet | "Put last quarter's new referrals in a sheet by referring GP with patient count." | Your own endpoint, called from a sheet or n8n |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Gentu API

Gentu has no self-serve API key; the Magentus Healthcare API is open only to approved developer partners through the Gentu Marketplace (checked 26 Nov 2026). With Cotlet.dev you build your own Gentu API: show your AI agent a job once in your signed-in Gentu account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/gentu

Endpoints you can build in a few minutes (none of them exists until you build it):

- `referrals-by-gp`: New referrals in a date range grouped by referring GP
- `expiring-referrals`: Booked patients whose referral expires before the visit
- `rejected-claims`: Rejected or unpaid Medicare, DVA and fund claims with the reason
- `banking-summary`: Today's Banking report by payment type
- `unsent-letters`: Consult letters still drafts or not sent to the referring GP
- `request-referral`: Send a request to a patient's GP after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/referrals-by-gp`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Gentu tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"gentu":{"command":"uvx","args":["gentu-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t gentu-mcp .
docker run -i --rm -e COTLET_API_KEY gentu-mcp
```

Tools: `gentu_guide`, `gentu_status`, `gentu_open`, `gentu_read`, `gentu_click`, `gentu_type`, `gentu_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install gentu-mcp        # or run it once: uvx gentu-mcp connect
gentu-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 gentu_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 gentu_agent.py status    # is Gentu ready in your Cotlet.dev account
python3 gentu_agent.py guide     # Gentu screens and sign-in link
python3 gentu_agent.py read      # open Gentu, read the page, close the browser
python3 gentu_agent.py tools     # list Cotlet.dev tools
python3 gentu_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Gentu

These are real jobs Gentu users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Gentu account.

### Referrals and letters

#### Can AI find Gentu patients whose GP referral expires before their appointment and draft a request to each GP?

Yes. With Cotlet, ChatGPT or Claude reads the next four weeks of appointments in your signed-in Gentu account, checks each patient's referral dates on the Referrals screen and lists the ones that have expired or will expire before the visit, with a draft request for each GP. Nothing is sent until you say yes.

Ask your agent: "Which patients booked in the next 4 weeks have a GP referral that has expired or expires before the visit? Draft a request to each GP."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to get the list by email.

#### Can AI help link unlinked letters and results in Gentu to the right patient?

Yes. With Cotlet, your agent opens the unlinked letters and results in your signed-in Gentu account, lists the ones older than two days and suggests the patient each one belongs to from the name and date of birth. Nothing is linked until you say yes.

Ask your agent: "List unlinked letters and results older than 2 days in Gentu and suggest the patient each one belongs to. Do not link anything yet."

As an API endpoint: Yes. Save the unlinked list as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier.

#### Can AI tell me which consult letters in Gentu have not gone to the referring GP?

Yes. With Cotlet, your agent reads last week's consult letters in your signed-in Gentu account and the Referral Report, and lists the letters still in draft or not yet sent to the referring GP, with patient and doctor.

Ask your agent: "Which consult letters from last week are still drafts or not sent to the referring GP in Gentu? List patient, doctor and GP."

As an API endpoint: Yes. Save the unsent letter list as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier.

#### How do I get Gentu referral data into a spreadsheet, such as new referrals by referring GP?

Yes. Gentu's reports run in the account and the patient list exports. With Cotlet, your agent reads last quarter's Referral Report in your signed-in account and puts new referrals in a sheet by referring GP, with the patient count for each.

Ask your agent: "Put last quarter's new referrals from Gentu in a sheet by referring GP with the number of patients for each."

As an API endpoint: Yes. Save the referral count as an endpoint in Cotlet that returns JSON per GP, and call it each quarter from n8n or Make to fill a Google Sheet.

### Claims and banking

#### Can AI list the rejected Medicare and DVA claims in Gentu this month with the rejection reason?

Yes. Gentu has a page for resolving claim exceptions and rejections. With Cotlet, your agent reads rejected and unpaid Medicare, DVA and fund claims in your signed-in account and lists each with the reason, so you fix them in one pass.

Ask your agent: "Which Medicare, DVA or fund claims in Gentu were rejected or are still unpaid this month? Show the rejection reason for each."

As an API endpoint: Yes. Save the claims check as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### Can AI check the Gentu Banking report every day and match it to the bank deposit?

Yes. Gentu runs the Banking report itself. With Cotlet, your agent opens it in your signed-in account each day and summarises today's payments by payment type, so you can match the totals to the bank deposit.

Ask your agent: "Summarise today's Gentu Banking report by payment type so I can match it to the bank deposit."

As an API endpoint: Yes. Save the banking summary as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier to get it by email.

### Appointments and reminders

#### Can AI offer a cancelled slot in Gentu to the waitlist?

Partly. Gentu has an Appointment Waitlist. With Cotlet, an automation checks it in your signed-in account every 15 minutes in the cloud, finds patients who fit an open slot and drafts an SMS to the first two. Cotlet does not send texts itself, so you send them. Nothing is booked until you say yes.

Ask your agent: "A slot opened on Friday at 9am in Gentu. Who on the waitlist can take it? Draft an SMS to the first two."

#### Can AI find the failed SMS reminders in Gentu so we can call those patients?

Partly. Gentu sends SMS reminders for appointments on its own, through its SMS schedules. With Cotlet, your agent reads this week's appointments and reminder messages in your signed-in account and lists the patients whose reminder is marked failed, so your team can call them. It cannot see whether a text reached a phone.

Ask your agent: "Which SMS reminders failed this week in Gentu? List patient, phone and appointment so we can call them."

As an API endpoint: Yes. Save the failed reminder list as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier.

### Daily checks

#### Can AI do the practice manager's daily checks in Gentu?

Yes. Gentu has the screens for each check, but someone has to open them every day. With Cotlet, your agent goes through them in your signed-in account each morning: expiring referrals, unlinked letters, rejected claims and the Banking report, and sends you one short list. An automation can run it every weekday morning in the cloud.

Ask your agent: "Do my daily Gentu checks: referrals expiring before a visit, unlinked letters, rejected claims and the Banking report. Give me one short list."

As an API endpoint: Yes. Save the daily checks as endpoints in Cotlet and call them every morning from n8n, Make or Zapier to get one email.

## Questions from Gentu users

**Does Gentu have an API?**

Gentu has no self-serve API key; the Magentus Healthcare API is open only to approved developer partners through the Gentu Marketplace (checked 26 Nov 2026). With Cotlet.dev you build your own Gentu API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/gentu

**How do I connect Gentu to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Gentu once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Gentu API key.

**Is there a way to use Claude with Gentu?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Gentu account.

**Is there a Gentu MCP server?**

Gentu has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Gentu account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Can I get Gentu data into a spreadsheet without being a Marketplace partner?**

Yes. Your AI opens the report in your signed-in Gentu account, reads it and fills your sheet. Gentu has no self-serve API key (checked 26 Nov 2026), so this skips the partner process.

**Can AI chase rejected Medicare and DVA claims in Gentu?**

Yes. It reads the rejected claims, groups them by reason and prepares the fix on each one. It resubmits only after your OK.

## Find it on

- [Gentu on Cotlet.dev](https://cotlet.dev/integrations/mcp/gentu?utm_source=github&utm_medium=readme&utm_campaign=gentu&utm_content=find)
- [PyPI package gentu-mcp](https://pypi.org/project/gentu-mcp/)
- [Odel](https://odel.app/modules/cotlet/gentu)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/gentu/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/gentu?utm_source=github&utm_medium=readme&utm_campaign=gentu

Start free: https://cotlet.dev/signup?app=gentu&utm_source=github&utm_medium=readme&utm_campaign=gentu
