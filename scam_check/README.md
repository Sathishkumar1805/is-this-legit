# Is This Legit?

You get a text saying you owe a toll. Is it real? Paste it in. The app searches live
sources, shows the red flags and the evidence, and says when it cannot verify.

Built at the Claude Community x Tavily Build Day (open lane).

## Run it

Needs Python 3.11+, [uv](https://docs.astral.sh/uv/), an Anthropic API key and a Tavily API key.

```bash
uv sync
cp .env.example .env    # then add ANTHROPIC_API_KEY and TAVILY_API_KEY
uv run scam_check/app.py
```

Open http://localhost:8000 and pick a sample, paste your own message, or upload a screenshot.
A screenshot is turned into text that you can review and edit before checking it.

Command line:

```bash
uv run scam_check/app.py --cli "You owe an unpaid toll, pay at http://..." --city Leander
```

## How it works

1. Card and Social Security numbers in standard formats are removed.
2. Claude writes four search queries.
3. Tavily runs two on government warning sites and two on the open web, skipping social media.
   If the message has a link, one more government-only search looks for the real website.
4. Pages that return "not found" are dropped, unless the whole site answers scripts that way.
5. Claude compares the message with up to 12 pages and proposes a verdict with quotes.
6. Code checks the quotes and can downgrade the verdict.

## Why code can overrule the model

- A quote is shown only if its words appear on the page it cites.
- A red flag is kept only if it quotes words that are in your message.
- A website named in the message cannot vouch for the message.
- "Matches official information" needs a checked government quote, no red flags and no demand
  for a risky payment.
- "Warning signs" needs at least one red flag or checked quote.
- Anything else becomes "Can't verify".

## Checks done by code

- **Where links really go.** The real domain of every link is shown. It is compared with the
  organization's website only if a government page supports that website, and that page is
  shown. Otherwise the app says it could not confirm it. The message's links are never opened.
  A match never means the message is safe.
- **Risky payments.** Gift cards, cryptocurrency, wire transfers and large upfront cash are
  matched by pattern, with the matched words shown. A sentence that reads as a warning against
  them is labeled a mention.

- **Risk checklist.** Urgency, payment request and link are each shown as "found" or "not
  detected". Not detected does not mean safe.
- **Source badges.** Each piece of evidence shows its domain and whether it is a government one.
  The badge says who published the page, not that the page is right or current.

## After the verdict

- "Report it" shows where to report: the Texas Attorney General for Texas, and the FTC and
  FBI (ic3.gov) for everyone. "Use my location" only preselects Texas or another state, using a
  rough outline checked inside the browser. In Texas it also fills the city box from a short
  built-in list. The coordinates are not sent or saved by this app, but the city name is sent
  with a check, like a typed one.

- "Copy family warning" copies the verdict and next steps only: nothing from the message, no
  names, links or businesses.

- "Can't verify" lists what was missing and how to check it. Items suggested by Claude are
  labeled, and any that carry a phone number or web address are dropped.
- "I already paid or clicked" gives recovery steps for card, password, gift card and link
  cases, quoted from FTC pages and linked. The text is fixed and was checked on Dec 12.

## Saved results

The "Saved result" buttons show answers recorded from earlier real runs, for use if the
network fails. They are labeled "saved result" on screen with the time they were recorded.

## Limits

- A quote being on a page does not prove it supports the verdict or that the page is current.
- The summary and the red flag explanations are written by Claude and are not fact-checked by code.
- There is no contractor license lookup. The roofer sample is a red-flag check.
- The website comparison often ends in "could not confirm", because it needs a government page
  that names the website.
- Payment matching is a list of English phrases, so other wording can be missed.
- There is no history or accounts.
- A screenshot is sent to Claude as it is. Card and Social Security numbers are removed only
  from the text read out of it, not from the picture.
- Names, phone numbers and addresses are not removed. Use made-up examples.
- Results vary from run to run.
