# Is This Legit?

**Event:** Claude Community x Tavily Build Day  
**Track:** Open lane  
**Code:** https://github.com/Sathishkumar1805/is-this-legit  
**Start here:** https://github.com/Sathishkumar1805/is-this-legit/blob/main/scam_check/README.md

## One line

Paste a suspicious text, flyer or door-to-door pitch and get the red flags, the evidence, and
an honest "can't verify" when the sources are not enough.

## The problem

You get a text saying you owe a toll. Is it real? The message is written to rush you, and
checking it yourself means finding the right agency and the right warning among many pages.

## What it does

A resident pastes a message or uploads a screenshot of it. The app searches live sources and
returns:

- a verdict: warning signs, matches official information, or can't verify
- the words in the message that are red flags, highlighted
- where each link really goes, compared with the official website only when a government page
  supports it
- an alert, decided by code, for gift card, cryptocurrency, wire or upfront cash demands
- a family warning to copy, with nothing from the message in it
- a risk checklist (urgency, payment request, link), each shown as found or not detected,
  never as safe
- what to do now, plus recovery steps quoted from the FTC if you already paid or clicked
- for "can't verify", what was missing and how to check it
- evidence: quotes with links, each badged with its domain as government or not government

## How it uses Claude and Tavily

- **Claude** (`claude-sonnet-5-5`) reads screenshots, plans four searches, then compares the
  message with the pages and proposes a verdict.
- **Tavily** searches government warning sites and the open web and returns the page text that
  Claude reads and the code checks quotes against.

## What makes it different

Claude proposes the verdict. Code decides how strong that verdict may be.

- A quote is shown only if its words are on the page it cites.
- A website named in the message cannot vouch for the message.
- "Matches official information" needs a checked government quote and no red flags.
- Anything that cannot be backed up becomes "Can't verify".

## Built with

Python, the `anthropic` SDK, `tavily-python`, Python's built-in web server, and one HTML page
with plain CSS and JavaScript. Started from the Tavily hackathon starter.

## Limits

- A quote being on a page does not prove it supports the verdict or that the page is current.
- The summary and the red flag explanations are not fact-checked by code.
- There is no contractor license lookup.
- A screenshot is sent to Claude as it is. Names, phone numbers and addresses are not removed
  from anything, so demo with made-up examples.
- We have not seen a "matches official information" verdict in a real run.

## Next

A contractor license lookup, and testing with real phone screenshots and photos of paper flyers.
