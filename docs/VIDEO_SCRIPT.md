# AgentX demo video script (3:00)

AgentX Challenge 1: Anticipatory Commerce · Techfest, IIT Bombay 2026-27

## Before you record

1. Open a terminal in `E:\techfest mumbai\AgentX\agentx-anticipatory-commerce` and run:
   ```
   python demo/server.py
   ```
2. Open two tabs in Chrome or Edge, both full screen (F11):
   - **Tab 1, website:** http://localhost:8765
   - **Tab 2, live demo:** http://localhost:8765/demo, with speed set to **Normal**
3. Keep a second terminal ready in the same folder, with this already typed:
   ```
   python evaluate.py --agent my_agent.py
   ```
4. Record with OBS, or the Windows Game Bar (Win + Alt + R). Do one dry run first.
5. If you use the mic, allow microphone access in a dry run so the browser does not ask during the take.

---

## Hook · 0:00–0:20

*Website, top of page. Reload tab 1 just before you start, so the hero plays from the beginning. Let the tiles fall and the product card slam in.*

> "Every tile here is one of 1,074 real products. Shopping assistants wait until you finish talking, then search. AgentX reads each word as you say it. Watch the catalogue fall away until one product is left, and it's shown three words before the shopper finishes."

## A plain request · 0:20–0:50

*Live demo. Switch to tab 2. Click the **Plain** card: "hi, I want Loomsy navy blue casual sneakers…"*

> "Words arrive one at a time. The filter boxes fill in: brand, colour, category. Once it knows the category, it runs one search, and the tile wall drops from a thousand products to a handful. Budget and size narrow it to one. It's sure enough, so it shows the product with three words still to come."

*Point at the red "3 WORDS EARLY" stamp and the "1,074 → 9 → 5 → 1" trail.*

## A correction · 0:50–1:20

*Click the first **Correction** card: "show me maroon size M, oops, XS Tanaro kurta…"*

> "Real people correct themselves. The shopper says size M, then 'oops, XS'. The size box turns red and shows 'was M'. AgentX was still waiting for the product type, so it never showed a size M. At 'kurta' it searches, finds one match and shows it five words early. The underlined words are the part the shopper didn't need to say."

## Hindi–English · 1:20–1:45

*Click the **mic** button and say the request below. If the mic mishears it, type it instead and press Enter.*

`mujhe kaala Pacevo running shoes size nine chahiye, chaar hazaar tak, for my brother`

> "It understands Hindi–English too. Kaala is black, chaar hazaar tak means up to four thousand. It finds the Pacevo running shoes six words before the end."

## How it decides · 1:45–2:15

*Website, section 03. Switch to tab 1 and scroll to **Confidence**. Point at the lime bars, then at the red 0.95 line on the chart.*

> "The key idea: a late detail can only narrow a match. Only a correction can break it. So AgentX asks how often a single match was right in this exact spot in a sentence. Mid-sentence it's 99%. Right after a comma it's only 59%, so it waits. The scoring formula puts break-even near 93%, so AgentX only shows a product above 95%."

## Results · 2:15–2:40

*Run the evaluate command in the second terminal and let the result appear. Then scroll the website to **Results**.*

> "On the 300 public development requests, which we tuned on, AgentX gets every answer right, against 53% for the baseline, with zero wrong products shown. Score: 46.5 against 20. It averages just over one search per request, uses no LLM calls, and takes about a tenth of a millisecond per word. Corrections, late details and Hinglish all score above 43 with zero wrong."

## Close · 2:40–3:00

*Scroll to the bottom of the website: "JUST SAY IT."*

> "No waiting for the full sentence, and no wrong guesses on our test set. AgentX: the right product, before you finish asking."

---

## Tips

- Each live demo example takes 8–12 seconds at Normal speed.
- If you run over 3:00, shorten the "How it decides" section first.
- You can record the voice-over separately and line it up in Clipchamp, which is built into Windows.
- Export as MP4 at 1080p. Keep it at 3:00 or under.
