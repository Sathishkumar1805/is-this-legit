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
4. Pages that return "not found" are dropped, unless the whole site answers scripts that way.
5. Claude compares the message with up to 12 pages and proposes a verdict with quotes.
6. Code checks the quotes and can downgrade the verdict.

## Why code can overrule the model

- A quote is shown only if its words appear on the page it cites.
- A red flag is kept only if it quotes words that are in your message.
- A website named in the message cannot vouch for the message.
- "Matches official information" needs a checked government quote and no red flags.
- "Warning signs" needs at least one red flag or checked quote.
- Anything else becomes "Can't verify".

## After the verdict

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
- There is no history or accounts.
- A screenshot is sent to Claude as it is. Card and Social Security numbers are removed only
  from the text read out of it, not from the picture.
- Names, phone numbers and addresses are not removed. Use made-up examples.
- Results vary from run to run.
