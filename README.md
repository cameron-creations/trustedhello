<img src="https://trustedhello.com/logo.png" alt="TrustedHello" width="72" height="72">

# TrustedHello MCP server

Check US phone numbers for signs of a scam from Claude, ChatGPT or your own AI agent.

```
https://api.trustedhello.com/mcp
```

It's a hosted server, so there is nothing to install or run. Add the address above, sign in to TrustedHello and say yes.

This page has setup instructions only. The server's code isn't public.

[Developer page](https://trustedhello.com/developers) · [Create an account](https://app.trustedhello.com/signin#new) · [API terms](https://trustedhello.com/api-terms) · [Email us](mailto:contactus@trustedhello.com)

## What it can check

| Tool | What you get | Price |
| :-- | :-- | :-- |
| `check_phone_number` | The type of line, the phone company, whether the number seems to be in use, and the FTC reports, turned into one plain result with reasons | 5¢ |
| `ftc_scam_reports` | How many unwanted or scam calls people reported to the Federal Trade Commission for a number, and how many said the caller pretended to be someone else | 1¢ |

Both tools take one input, `phone`, a 10 digit US phone number. A check that gives no answer is free, and so is a request we turn down.

## Before you start

You need a TrustedHello business account in the United States. Checks are prepaid, from $50. That covers 1,000 phone number checks or 5,000 FTC lookups. It's one payment and it does not renew.

1. [Create an account](https://app.trustedhello.com/signin#new).
2. Add money on [your API page](https://app.trustedhello.com/developers).
3. Connect your AI app with the steps below.

## Connect

### Claude, on the web or desktop

1. Open [your connectors](https://claude.ai/customize/connectors), select **Add**, then **Add custom connector**.
2. Paste `https://api.trustedhello.com/mcp`. Keep the sign in settings Claude picks, then select **Add**.
3. Select **Connect**, sign in to TrustedHello and say yes.

On a Team or Enterprise plan, an owner adds it in the organization's settings first.

### Claude Code

```
claude mcp add --transport http trustedhello https://api.trustedhello.com/mcp
```

Start Claude Code, type `/mcp`, pick **trustedhello** and choose **Authenticate**.

### ChatGPT

1. Open [your plugins](https://chatgpt.com/plugins), select the plus button, then **Add custom MCP server**.
2. Enter a name and `https://api.trustedhello.com/mcp`, and choose **OAuth**.
3. Create it, install it, then sign in to TrustedHello and say yes.

Some accounts and workspaces don't offer this option.

### Your own agent

Any MCP client that speaks Streamable HTTP can connect. It can sign in with OAuth, or send a key from [your API page](https://app.trustedhello.com/developers) as a header:

```
Authorization: Bearer thk_…
```

Keep the key on your server. The server speaks MCP version 2026-07-28, and older ones back to 2025-03-26.

Would you rather call plain JSON over HTTPS? See the [developer page](https://trustedhello.com/developers) and the [OpenAPI description](https://api.trustedhello.com/openapi.json).

## Things to ask

* "Someone called me from 801 555 0111 and said they were my bank. Check the number."
* "Has anyone reported 801 555 0111 to the FTC?"
* "Check the phone number on this invoice before I call it."

## What comes back

This is a made up number and result.

```json
{
  "result": "be_careful",
  "summary": "Be careful.",
  "reasons": ["An internet number. Anyone can get one in minutes."],
  "notes": ["Many honest businesses use internet numbers too."],
  "checks_done": 4,
  "checks_total": 4,
  "not_checked": [],
  "phone": "+18015550111",
  "facts": {
    "type_of_line": "Internet number, not tied to an address",
    "phone_company": "Example Phone Company",
    "in_use_lately": "Yes",
    "reports_to_the_ftc": "None since September 2026"
  },
  "disclaimer": "These checks can miss scams and can flag honest people. Never treat a result as proof that someone is who they say they are.",
  "cost_cents": 5,
  "balance_cents": 4995
}
```

| Result | What it means |
| :-- | :-- |
| `high_risk` | A strong warning sign, or more than one. |
| `be_careful` | One sign that something may be off. |
| `no_warning_signs` | We found nothing. That does not mean it is safe. |

## What it can't do

* It can miss scams, and it can flag honest people by mistake.
* It can't prove who is calling. Caller ID can be faked, and scammers borrow innocent numbers.
* It doesn't say who owns a number.
* The FTC does not check the reports it publishes.

If someone is rushing you to pay or share a code, stop. Call the person back at a number you already know.

## Limits

Your account starts with a limit of 500 checks a day, and you can change it on [your API page](https://app.trustedhello.com/developers). One company can run up to 100 phone number checks and 1,667 FTC lookups a day. There is also a daily limit for all customers together. Need more? [Email us](mailto:contactus@trustedhello.com).

Prices are in US dollars and sales tax may apply. If this page and the [developer page](https://trustedhello.com/developers) differ, the developer page is right.

## Privacy and rules

* We count your checks for billing. We don't keep the numbers you send. To answer, we pass each one to the companies that hold the data.
* A connected app can run checks and see your balance. It can't see your team, contacts or confirm calls, and it can't add money. Disconnect it at any time.
* Show the notes and the disclaimer that come with a result.
* Don't use a result to decide on credit, insurance, a job or a home.
* Don't build a list or a competing data product from the results.

The full rules are in the [API terms](https://trustedhello.com/api-terms).

## Get help

* **Setup problem or idea:** [open an issue](https://github.com/cameron-creations/trustedhello/issues). Issues are public, so leave out keys, real phone numbers and anything about your account.
* **Account, billing or a security problem:** email [contactus@trustedhello.com](mailto:contactus@trustedhello.com). Please don't open an issue for these.
