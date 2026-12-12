# Demo: Is This Legit? (2 minutes)

## Before you go up
- [ ] Server running: `uv run scam_check/app.py`
- [ ] Browser at http://localhost:8000, page freshly reloaded, zoomed to about 125%
- [ ] Notifications off, other tabs closed
- [ ] Network working: run one sample, then reload the page

## 0:00 - 0:20  The problem
> "Your phone buzzes: you owe a toll of six dollars ninety-nine. Pay today or it's fifty more.
> Is it real? Searching yourself takes time, and the message is built to rush you."

## 0:20 - 1:20  Live run
**Click "Sample: toll text", then "Check it".**

While the steps tick off (about 15 to 25 seconds):
> "This is a made-up example. Claude plans the searches. Tavily searches government warning
> sites and the open web. Dead pages get dropped. Claude compares the message with what it
> found, and then code checks every quote against its page."

When the verdict appears, point at each part:
> "Red: warning signs. Each red flag quotes the message itself. Then what to do now. And the
> evidence: the exact words, with a link, marked government or other source."

**Point at the first government card.**

**Point at "Already paid or clicked?" (don't click it).**
> "And if you already paid or clicked, recovery steps quoted from the FTC are one tap away."

If the summary mentions the Harris County Toll Road Authority:
> "It also found that TxTag accounts moved to Harris County. That is why live search matters."

## 1:20 - 1:50  Why code can overrule the model
> "Claude only proposes the verdict. Code decides how strong it can be. A quote that is not on
> its page is thrown out. A website named in the message cannot vouch for itself. To say
> something matches official information takes a checked government quote and no red flags.
> Otherwise the answer is 'Can't verify'. A scam checker that guesses 'safe' is worse than none."

## 1:50 - 2:00  Limits and next
> "A quote on a page doesn't prove the page is current, and there's no contractor license
> lookup yet. Next: that lookup."

## If the live run fails or takes more than 40 seconds
**Reload the page, click "Saved result: toll text".**
> "The network is slow, so here is a result saved from an earlier real run. It says so on screen."

## Likely questions
- **Can it tell me something is safe?** It can say a message matches official information.
  We have not seen that verdict in a real run, and it is never proof the sender is genuine.
- **What leaves my computer?** The message goes to Claude, and search queries go to Tavily.
  Card and Social Security numbers in standard formats are removed from text first. Names, phone
  numbers and addresses are not. A screenshot is sent to Claude as it is.
- **Has the code overruled Claude in a real run?** Not one we noticed. The rules are a guard
  for when it gets something wrong.
