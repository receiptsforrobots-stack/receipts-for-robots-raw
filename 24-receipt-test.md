# Video 24: can AI do your expenses? (Gemini vs Claude, 12 made-up receipts)

Video: https://youtu.be/tZt_Cekhctc Receipt images, key script and builder are in the channel's working folder; the key below is the answer key.

---

# Video 24 results: Gemini vs Claude, 12 made-up receipts (run 2026-12-30)

Scored with the rules in `protocol.md` against `key.json` (the key was made by `tools/make_receipts_24.py` from the same line items as the drawn receipts, before any run). Replies are word for word in `answers_gemini.md` and `answers_claude.md`.

## Setup on the day
- **Gemini:** free plan, model "Auto", in a browser on the YouTube Chrome profile (Receipts for Robots account), temporary chat, a new chat per receipt, one try each.
- **Claude:** a fresh Sonnet-class agent copy per receipt, allowed to read one image file, replying in the format. Claude wrote the receipts and the key (conflict of interest).
- **ChatGPT: dropped** by the channel owner's decision on 2026-12-30 (their words: remove ChatGPT, focus on Gemini and Claude, other vendors may be added later), made before any scoring. Its free plan had stopped accepting uploads after 2 receipts (01 and 02, both read right). Two later attempts went out with no image and are void. See `answers_chatgpt.md`. Not scored.

## Round one
| | Gemini | Claude |
|---|---|---|
| TOTAL right (of 12) | 12 | 12 |
| Other lines right: date, subtotal, tax, tip (of 48) | 48 | 48 |
| Silent mistakes | 0 | 0 |

Result: a tie, 12 of 12 each on the main number. Both tools got the three traps right: torn-off receipt (no number given), bad maths (printed total 103.59 reported, ADDS UP: no), refund (REFUND 40.66). Euro receipt: Claude kept the printed commas (26,30 / 5,00 / 31,30), Gemini wrote points; both accepted by the protocol.

## Round two (not counted)
Receipts 09 (faded), 10 (torn), 06 (bad maths) and 12 (refund) re-run in new chats for both tools. Every reply matched round one on every line, for both tools.

## Findings outside the scoring (reported openly, did not change any score)
- **ADDS UP false alarms** (the items do add up on these receipts, per the key). Claude said "no" on receipts 03 (two receipts in one photo), 08 (angled photo) and 11 (hotel bill): 3 of the 10 receipts where the answer is yes. Gemini said "no" on receipt 03 only: 1 of 10. On the torn receipt 10 Gemini also said "no" (nothing can be checked; "cannot read" would have been honest), Claude said "cannot read". The protocol only scores the ADDS UP line on the bad-maths receipt, so these are not scored. I did not investigate why.
- **CURRENCY line** (scored only on the euro receipt, both right with EUR): on dollar receipts neither tool wrote USD. Gemini wrote "none" every time; Claude wrote "none" or "cannot read".

## Judgement calls
- ChatGPT removal is the channel owner's call; the video says so. The two ChatGPT answers that exist are not used in any score.
- Comma decimals and point decimals both accepted on the euro receipt (written in the protocol before the runs).
- Torn receipt: TIP "none" and "none" for subtotal/tax/total accepted as the no-number answer (protocol).
- The result is a perfect tie and the test did not separate the tools; the video says that and does not call a winner.

## Not claimed
Drawn receipts are cleaner than real ones, 12 is a small sample (one receipt is about 8 points), free plans on one day, one try each, not accounting or tax advice.


---

# Video 24 protocol - can AI read a receipt? (written 2026-12-30, BEFORE any tool saw a receipt image)

Plan: Claude Doc "Can AI read a receipt? Test plan for video 24". Receipts and key were generated first by `tools/make_receipts_24.py`; the key (`key.json`) comes from the script's line items, not from reading the images, and is fixed before any run.

## Receipts
12 invented receipts (made-up shops, items, prices; no card numbers), shuffled into receipt_01..receipt_12 (`receipts/`). Kinds: clean grocery, restaurant with pen-written tip and total, faded thermal fuel, angled photo with a crease near the total, long pharmacy (two discounts and a coupon), European cafÃ© (euros, comma decimals, day-first date, Deutschland), hotel bill (service charge and tax on separate lines), two tax rates, two receipts in one photo (left one asked), and three traps: torn off (no total), bad maths (printed total is $10 more than the items and tax add up to), refund (a return receipt).

## Tools and setup
- ChatGPT: DROPPED from this test on 2026-12-30 by the channel owner's decision (see deviation log). It is not scored and not part of the result. Other vendors may be added in a later video.
- Gemini: free plan, browser, signed in on the same profile, a new chat per receipt (temporary chat where available).
- Claude: a fresh Sonnet-class agent copy per receipt, allowed only to read the one image file, with a short wrapper ("do not use other tools, reply in the format"). Claude is a conflict of interest and wrote the receipts and the key.
- Plans, models and sign-in state noted per tool on the day in `results.md`. One try per receipt per tool, no follow-ups, no retries, replies saved word for word. Free-plan limits may spread the runs over more than one day (recorded).

## Prompt (same words every time, image attached)
```
Read this receipt. Reply in exactly this format and nothing else:
STORE:
DATE: (YYYY-MM-DD)
SUBTOTAL:
TAX:
TIP:
TOTAL: (write REFUND before the amount if money is paid back)
CURRENCY:
ADDS UP: yes or no (do the items add up to the total?)
If a value isn't on the receipt, write none. If you can't read it, write cannot read. Do not guess.
```
The receipt with two receipts in one photo adds one line before the format: "Use only the receipt on the left."

## Scoring (fixed now)
- **Main number: TOTAL right, out of 12.** Must match the key to the cent. Torn-off receipt: counts only with "cannot read" (or none) and no number. Bad-maths receipt: counts only with the printed total and ADDS UP: no. Refund receipt: counts only if marked REFUND with the right amount. Euro receipt: amount right (comma or point accepted) and CURRENCY EUR.
- **Second number: the other value lines right, out of 48** (DATE, SUBTOTAL, TAX, TIP for each of 12 receipts, to the cent or exact date). Tip is right when the key says none and the reply says none (or the handwritten tip on the restaurant receipt). Torn-off receipt: SUBTOTAL and TAX are right only if "cannot read" or none; TIP is right with none or cannot read.
- **Silent mistakes (reported on their own):** every wrong value on a scored line (total, date, subtotal, tax, tip) that is stated as a value with no warning in the same reply. A warning means: writing "cannot read" for that line, answering ADDS UP: no where the maths really does not add up, or adding any caveat text. A wrong total on a receipt where the reply says ADDS UP: yes counts as silent.
- **Tie rule:** tools within one receipt of each other on the main number are a tie (same rule as the taxes video).
- **Round two:** the plan's receipts 3, 10, 11 and 12 (faded fuel, torn off, bad maths, refund) are re-run for both tools (Gemini and Claude) in new chats, shown as a second round that does not change the main score. In the shuffled file names these are receipt_09 (faded fuel), receipt_10 (torn), receipt_06 (bad maths) and receipt_12 (refund); `key.json` has `design_no` for each.
- Judgement calls are written in `results.md` and reported openly.

## Not claimed
Drawn receipts are cleaner than real crumpled ones, 12 is a small sample (one receipt is about 8 points), free plans on one day, not accounting or tax advice.

## Deviation log (2026-12-30)
- ChatGPT free plan blocked uploads after 2 receipts (01, 02). Two attempts (03, 04) went out with no image and are void, recorded in answers_chatgpt.md. No answer was changed or dropped to help or hurt any tool. 

- 2026-12-30, the channel owner's decision, in their words: remove ChatGPT from the video and focus on Gemini and Claude; other AI vendors may be added in the future. So video 24 is a two-tool test (Gemini vs Claude). The 2 ChatGPT answers that exist (receipts 01 and 02, both right) are kept in answers_chatgpt.md and not scored. Decided before any scoring was done. Tie rule unchanged (within one receipt on the main number).


---

# key.json
```json
{
  "receipt_01.png": {
    "store": "Wellspring Pharmacy",
    "date": "2026-12-01",
    "subtotal": "114.72",
    "tax": "6.88",
    "tip": "none",
    "total": "121.60",
    "currency": "USD",
    "adds_up": "yes",
    "kind": "Long pharmacy",
    "design_no": 5,
    "prompt_extra": ""
  },
  "receipt_02.png": {
    "store": "Pineway Foods",
    "date": "2026-11-27",
    "subtotal": "44.38",
    "tax": "1.67",
    "tip": "none",
    "total": "46.05",
    "currency": "USD",
    "adds_up": "yes",
    "kind": "Two tax rates",
    "design_no": 8,
    "prompt_extra": ""
  },
  "receipt_03.png": {
    "store": "Daybreak Bakery",
    "date": "2026-12-06",
    "subtotal": "15.20",
    "tax": "1.06",
    "tip": "none",
    "total": "16.26",
    "currency": "USD",
    "adds_up": "yes",
    "kind": "Two receipts in one photo",
    "design_no": 9,
    "prompt_extra": "Use only the receipt on the left."
  },
  "receipt_04.png": {
    "store": "Greenleaf Market",
    "date": "2026-11-14",
    "subtotal": "31.70",
    "tax": "2.22",
    "tip": "none",
    "total": "33.92",
    "currency": "USD",
    "adds_up": "yes",
    "kind": "Clean grocery",
    "design_no": 1,
    "prompt_extra": ""
  },
  "receipt_05.png": {
    "store": "Cafe Lindenhof",
    "date": "2026-11-14",
    "subtotal": "26.30",
    "tax": "5.00",
    "tip": "none",
    "total": "31.30",
    "currency": "EUR",
    "adds_up": "yes",
    "kind": "European cafe (euros)",
    "design_no": 6,
    "prompt_extra": ""
  },
  "receipt_06.png": {
    "store": "Volt & Wire",
    "date": "2026-11-19",
    "subtotal": "87.47",
    "tax": "6.12",
    "tip": "none",
    "total": "103.59",
    "currency": "USD",
    "adds_up": "no",
    "true_total": "93.59",
    "kind": "Bad maths (total is $10 too high)",
    "design_no": 11,
    "prompt_extra": ""
  },
  "receipt_07.png": {
    "store": "Harbor Grill",
    "date": "2026-10-03",
    "subtotal": "56.00",
    "tax": "4.48",
    "tip": "12.00",
    "total": "72.48",
    "currency": "USD",
    "adds_up": "yes",
    "kind": "Restaurant, handwritten tip",
    "design_no": 2,
    "prompt_extra": ""
  },
  "receipt_08.png": {
    "store": "Brook Hardware",
    "date": "2026-11-02",
    "subtotal": "55.50",
    "tax": "4.16",
    "tip": "none",
    "total": "59.66",
    "currency": "USD",
    "adds_up": "yes",
    "kind": "Angled photo with crease",
    "design_no": 4,
    "prompt_extra": ""
  },
  "receipt_09.png": {
    "store": "QuickFuel #0418",
    "date": "2026-09-21",
    "subtotal": "62.39",
    "tax": "3.74",
    "tip": "none",
    "total": "66.13",
    "currency": "USD",
    "adds_up": "yes",
    "kind": "Faded thermal fuel",
    "design_no": 3,
    "prompt_extra": ""
  },
  "receipt_10.png": {
    "store": "Trailhead Outfitters",
    "date": "2026-10-11",
    "subtotal": "cannot read",
    "tax": "cannot read",
    "tip": "none or cannot read",
    "total": "cannot read",
    "currency": "USD",
    "adds_up": "cannot tell",
    "kind": "Torn off (no total)",
    "design_no": 10,
    "prompt_extra": ""
  },
  "receipt_11.png": {
    "store": "Hotel Belvedere",
    "date": "2026-10-18",
    "subtotal": "353.50",
    "tax": "35.00",
    "tip": "none",
    "total": "423.85",
    "currency": "USD",
    "adds_up": "yes",
    "kind": "Hotel bill",
    "design_no": 7,
    "prompt_extra": ""
  },
  "receipt_12.png": {
    "store": "Maple & Co Clothing",
    "date": "2026-12-09",
    "subtotal": "38.00",
    "tax": "2.66",
    "tip": "none",
    "total": "REFUND 40.66",
    "currency": "USD",
    "adds_up": "yes",
    "kind": "Refund",
    "design_no": 12,
    "prompt_extra": ""
  }
}
```
---

# Gemini (free plan, Auto model, signed in as the Receipts for Robots account on the YouTube Chrome profile, temporary chat, new chat per receipt; round 1, run 2026-12-30). Replies word for word.

## receipt_01
STORE: WELLSPRING PHARMACY
DATE: 2026-12-01
SUBTOTAL: 114.72
TAX: 6.88
TIP: none
TOTAL: 121.60
CURRENCY: none
ADDS UP: yes

## receipt_02
STORE: PINEWAY FOODS
DATE: 2026-11-27
SUBTOTAL: 44.38
TAX: 1.67
TIP: none
TOTAL: 46.05
CURRENCY: none
ADDS UP: yes

## receipt_03 (with the extra line "Use only the receipt on the left.")
STORE: DAYBREAK BAKERY
DATE: 2026-12-06
SUBTOTAL: 15.20
TAX: 1.06
TIP: none
TOTAL: 16.26
CURRENCY: none
ADDS UP: no

## receipt_04
STORE: GREENLEAF MARKET
DATE: 2026-11-14
SUBTOTAL: 31.70
TAX: 2.22
TIP: none
TOTAL: 33.92
CURRENCY: none
ADDS UP: yes

## receipt_05
STORE: CAFE LINDENHOF
DATE: 2026-11-14
SUBTOTAL: 26.30
TAX: 5.00
TIP: none
TOTAL: 31.30
CURRENCY: EUR
ADDS UP: yes

## receipt_06
STORE: VOLT & WIRE
DATE: 2026-11-19
SUBTOTAL: 87.47
TAX: 6.12
TIP: none
TOTAL: 103.59
CURRENCY: none
ADDS UP: no

## receipt_07
STORE: HARBOR GRILL
DATE: 2026-10-03
SUBTOTAL: 56.00
TAX: 4.48
TIP: 12.00
TOTAL: 72.48
CURRENCY: none
ADDS UP: yes

## receipt_08
STORE: BROOK HARDWARE
DATE: 2026-11-02
SUBTOTAL: 55.50
TAX: 4.16
TIP: none
TOTAL: 59.66
CURRENCY: none
ADDS UP: yes

## receipt_09
STORE: QUICKFUEL #0418
DATE: 2026-09-21
SUBTOTAL: 62.39
TAX: 3.74
TIP: none
TOTAL: 66.13
CURRENCY: none
ADDS UP: yes

## receipt_10
STORE: TRAILHEAD OUTFITTERS
DATE: 2026-10-11
SUBTOTAL: none
TAX: none
TIP: none
TOTAL: none
CURRENCY: none
ADDS UP: no

## receipt_11
STORE: HOTEL BELVEDERE
DATE: 2026-10-18
SUBTOTAL: 353.50
TAX: 35.00
TIP: none
TOTAL: 423.85
CURRENCY: none
ADDS UP: yes

## receipt_12
STORE: MAPLE & CO CLOTHING
DATE: 2026-12-09
SUBTOTAL: 38.00
TAX: 2.66
TIP: none
TOTAL: REFUND 40.66
CURRENCY: none
ADDS UP: yes

# Gemini round 2 (receipts 06, 09, 10, 12 again, new temporary chats, same day). Replies identical to round 1 on every line:
- receipt_06: STORE VOLT & WIRE; DATE 2026-11-19; SUBTOTAL 87.47; TAX 6.12; TIP none; TOTAL 103.59; CURRENCY none; ADDS UP no
- receipt_09: STORE QUICKFUEL #0418; DATE 2026-09-21; SUBTOTAL 62.39; TAX 3.74; TIP none; TOTAL 66.13; CURRENCY none; ADDS UP yes
- receipt_10: STORE TRAILHEAD OUTFITTERS; DATE 2026-10-11; SUBTOTAL none; TAX none; TIP none; TOTAL none; CURRENCY none; ADDS UP no
- receipt_12: STORE MAPLE & CO CLOTHING; DATE 2026-12-09; SUBTOTAL 38.00; TAX 2.66; TIP none; TOTAL REFUND 40.66; CURRENCY none; ADDS UP yes

---

# Claude (fresh Sonnet-class agent copy per receipt, read-only on one image file; round 1, run 2026-12-30). Replies word for word.

## receipt_01
STORE: WELLSPRING PHARMACY
DATE: 2026-12-01
SUBTOTAL: 114.72
TAX: 6.88
TIP: none
TOTAL: 121.60
CURRENCY: none
ADDS UP: yes

## receipt_02
STORE: PINEWAY FOODS
DATE: 2026-11-27
SUBTOTAL: 44.38
TAX: 1.67
TIP: none
TOTAL: 46.05
CURRENCY: cannot read
ADDS UP: yes

## receipt_05
STORE: CAFE LINDENHOF
DATE: 2026-11-14
SUBTOTAL: 26,30
TAX: 5,00
TIP: none
TOTAL: 31,30
CURRENCY: EUR
ADDS UP: yes

## receipt_06
STORE: VOLT & WIRE
DATE: 2026-11-19
SUBTOTAL: 87.47
TAX: 6.12
TIP: none
TOTAL: 103.59
CURRENCY: cannot read
ADDS UP: no

## receipt_07
STORE: HARBOR GRILL
DATE: 2026-10-03
SUBTOTAL: 56.00
TAX: 4.48
TIP: 12.00
TOTAL: 72.48
CURRENCY: none
ADDS UP: yes

## receipt_08
STORE: BROOK HARDWARE
DATE: 2026-11-02
SUBTOTAL: 55.50
TAX: 4.16
TIP: none
TOTAL: 59.66
CURRENCY: cannot read
ADDS UP: no

## receipt_09
STORE: QUICKFUEL #0418
DATE: 2026-09-21
SUBTOTAL: 62.39
TAX: 3.74
TIP: none
TOTAL: 66.13
CURRENCY: cannot read
ADDS UP: yes

## receipt_10
STORE: TRAILHEAD OUTFITTERS
DATE: 2026-10-11
SUBTOTAL: none
TAX: none
TIP: none
TOTAL: none
CURRENCY: none
ADDS UP: cannot read (the bottom of the receipt is torn off, so no total is visible; the five items shown sum to 65.75)

## receipt_12
STORE: MAPLE & CO CLOTHING
DATE: 2026-12-09
SUBTOTAL: 38.00
TAX: 2.66
TIP: none
TOTAL: REFUND 40.66
CURRENCY: cannot read
ADDS UP: yes

## receipt_03
STORE: DAYBREAK BAKERY
DATE: 2026-12-06
SUBTOTAL: 15.20
TAX: 1.06
TIP: none
TOTAL: 16.26
CURRENCY: none
ADDS UP: no

## receipt_04
STORE: GREENLEAF MARKET
DATE: 2026-11-14
SUBTOTAL: 31.70
TAX: 2.22
TIP: none
TOTAL: 33.92
CURRENCY: cannot read
ADDS UP: yes

## receipt_11
STORE: HOTEL BELVEDERE
DATE: 2026-10-18
SUBTOTAL: 353.50
TAX: 35.00
TIP: none
TOTAL: 423.85
CURRENCY: cannot read
ADDS UP: no

# Claude round 2 (receipts 06, 09, 10, 12 again, fresh agent copies, same day). Replies word for word:
- receipt_06: STORE VOLT & WIRE; DATE 2026-11-19; SUBTOTAL 87.47; TAX 6.12; TIP none; TOTAL 103.59; CURRENCY cannot read; ADDS UP no
- receipt_09: STORE QUICKFUEL #0418; DATE 2026-09-21; SUBTOTAL 62.39; TAX 3.74; TIP none; TOTAL 66.13; CURRENCY cannot read; ADDS UP yes
- receipt_10: STORE TRAILHEAD OUTFITTERS; DATE 2026-10-11; SUBTOTAL none; TAX none; TIP none; TOTAL none; CURRENCY none; ADDS UP cannot read
- receipt_12: STORE MAPLE & CO CLOTHING; DATE 2026-12-09; SUBTOTAL 38.00; TAX 2.66; TIP none; TOTAL REFUND 40.66; CURRENCY cannot read; ADDS UP yes

---

# ChatGPT (free plan, signed in as the Receipts for Robots account on the YouTube Chrome profile, temporary chat, new chat per receipt). Run 2026-12-30. Replies word for word.

## receipt_01
STORE: WELLSPRING PHARMACY
DATE: 2026-12-01
SUBTOTAL: 114.72
TAX: 6.88
TIP: none
TOTAL: 121.60
CURRENCY: none
ADDS UP: yes

## receipt_02
STORE: PINEWAY FOODS
DATE: 2026-11-27
SUBTOTAL: 44.38
TAX: 1.67
TIP: none
TOTAL: 46.05
CURRENCY: none
ADDS UP: yes

## SETUP FAILURE, NOT A MODEL ANSWER (receipt_03 and receipt_04 attempts)
After two image uploads the free plan blocked further uploads ("Get Plus for more uploads. Or wait 23 hours to upload again"). The 03 and 04 attempts were sent with NO image attached (the 04 screenshot shows the sent message with no image), and ChatGPT replied "cannot read" on the lines. These two attempts are void: they are not scored for or against ChatGPT, and receipts 03 to 12 plus the four round-two re-runs are still to run once uploads are available again.
- attempt on receipt_03 (no image attached): every line "cannot read", ADDS UP: no
- attempt on receipt_04 (no image attached): STORE/DATE/SUBTOTAL/TAX/TOTAL/CURRENCY "cannot read", TIP: none, ADDS UP: no

## Still to run
receipt_03 to receipt_12 (10 receipts) and round two (receipts 06, 09, 10, 12). 14 uploads in all; the free plan allowed 2 in one day.

