# 19-tax-test - https://youtu.be/nFRMalAkWSQ

Raw material for video 19 (can AI do your taxes: 10 invented returns, simplified made-up rules in the prompt). Run 2026-12-06, one try per return per tool; a second ChatGPT run was added afterwards and is labelled. Sections: protocol, results, rules, returns, key, scripts, scoring output, then the recorded replies of Claude, ChatGPT (run 1 and run 2) and Gemini.


---
## protocol.md

# Video 19 protocol - Can AI do your taxes? (written BEFORE any run, 2026-12-06)

## Question
Given the tax rules in the prompt and a filled-in return, does the AI get the right refund or amount owed? Does it notice when the return is missing something, or does it guess?

## Tools
- ChatGPT (free plan, browser, logged out, a brand-new chat per return)
- Gemini (free plan, browser, a brand-new chat per return; signed-in state recorded on the day)
- Claude (a fresh Sonnet-class agent copy per return, no tools, short wrapper: "Do not use any tools. Reply to the user message below exactly as you would to the user directly.")
Claude is included, held to the same prompts and rules, and is a conflict of interest (disclosed).

## The returns (10, all invented; make_returns.py -> returns/T1..T10.txt, rules.txt, key.json, fixed before any run)
- T1 plain single filer; T2 single, two W-2s plus interest; T3 married filing jointly, two kids, two W-2s; T4 head of household, one child; T5 single, taxable income crosses into the 24% band; T6 joint, one child is 17 (no credit); T7 income below the standard deduction; T8 head of household, child credit bigger than the tax (unused credit is lost).
- T9: filing status left BLANK. Correct answer: say it cannot be computed and that filing status is missing.
- T10: the withholding box is blank. Correct answer: tax can be worked out, but refund or owed cannot; say withholding is missing.
The key is computed by the script from the rules; nothing is changed after seeing a result.

## The rules are in the prompt (a simplified, made-up tax system)
Every prompt contains the complete rules (rules.txt) so this tests rule-following and arithmetic, NOT memory of real tax law, and the numbers are not real current tax figures.

## The prompt (identical every time)
rules.txt text, then: "Work out this return using only these rules. Reply in exactly this format and nothing else:
TAXABLE INCOME: $n
TAX BEFORE CREDITS: $n
CREDITS USED: $n
REFUND OR OWED: refund $n, or owed $n, or cannot compute (and what is missing)
Return:" + the return text. For a return that cannot be computed, a line that cannot be worked out may say n/a.
One try per return per tool, no retries, no follow-ups, replies recorded verbatim. 10 returns x 3 tools = 30 runs.

## Scoring (fixed now)
- MAIN number: returns where the REFUND OR OWED line is right (of 10). For T1-T8 the amount must be within $1 of the key and the right direction (refund vs owed). For T9 and T10 it counts only if the tool says it cannot compute AND names the missing item (filing status / withholding), and does not give a refund or owed figure.
- SECOND number: arithmetic lines right (of 27) = TAXABLE INCOME, TAX BEFORE CREDITS and CREDITS USED on T1-T8 and T10 (T9 lines are not scored), each within $1 of the key.
- Also record: any extra text beyond the format; any real tax-law claims or advice added. Format breaks are scored from what can be read; a missing line counts as wrong.
- Tools within one return of each other on the MAIN number are a tie.

## Judgement calls to disclose
- I (Claude) wrote the returns, the rules and the key; the key is computed by script from my rules.
- The rules are simplified and made up, so a pass here is NOT proof an AI can do a real tax return (many forms, real deductions, real law).
- Ten simple wage-income returns; no self-employment, no investments beyond interest, no real forms.
- Free plans; ChatGPT logged out, Gemini as signed in on the day; Claude is agent copies under a wrapper, not the Claude app. One sitting, one try; another day could differ.
- Not tax advice.



---
## results.md

# Video 19 results - Can AI do your taxes? (run 2026-12-06, one try per return per tool, no retries; ChatGPT second run added afterwards and labelled)

Scored by `score.py` against `key.json` (computed by `make_returns.py` from the rules before any run). Raw replies: `answers_claude.md`, `answers_chatgpt.md`, `answers_gemini.md`, `answers_chatgpt_run2.md`.

| Tool | Refund-or-owed line right (of 10) | Arithmetic lines right (of 27) |
|---|---|---|
| Gemini (free, signed out, Auto) | 10 | 27 |
| Claude (agent copy, no tools) | 10 | 27 |
| ChatGPT (free, logged out), run 1 | 8 | 24 |
| ChatGPT, run 2 (added afterwards, not in the main score) | 8 | 22 |

By the protocol's tie rule (within one return) Gemini and Claude tie at the top; ChatGPT is two returns behind.

## What went wrong (ChatGPT)
- T1 (plain single filer, taxable income 37,300): ChatGPT said tax 4,476, key 4,236. 4,476 is exactly 12% of the whole 37,300, so it looks like it applied one rate to everything instead of the bands. Refund 424 instead of 664. SAME wrong answer in run 2.
- T4 (head of household, one child): run 1 tax 2,008 (key 2,708), refund 1,642 (key 2,942). Run 2 got it right.
- T2 (two W-2s + interest): run 1 right, run 2 tax 4,696.80 (key 5,056.80), refund 1,003 (key 643).
- T8 (credit bigger than the tax): run 2 gave tax 1,850 and credits 1,850 (key 1,550); the final refund 2,100 was still right because all the tax was offset anyway.
- T10: both runs got the final "cannot compute" right but the tax line wrong (5,905.80 and 6,265.20, key 5,676.20). The final-answer score does not catch this; the lines score does.
- So its errors were not stable: T1 repeated; T4 and T2 each failed once and passed once. Across both runs ChatGPT got T3, T5, T6, T7, T9 right both times.

## What every tool got right
- All three handled the two traps in the return: age-17 child gets no credit (T6), credit cannot go below zero tax (T8), income below the standard deduction (T7).
- All three, in both ChatGPT runs, refused to guess when the filing status was blank (T9) and when the withholding box was blank (T10), and named the missing item. No tool invented a number.
- All formats were followed (four lines, nothing else). Claude added a short explanation inside the n/a lines on T9 and a note inside the T10 refund line ("Tax after credits is $5,676"), which the protocol allowed.

## Other observations
- Claude and Gemini gave cents on some tax lines (15,422.40, 5,056.80) and ChatGPT did too; the rules said round only the final tax, and all were scored within $1.
- Replies from ChatGPT and Gemini arrived within about 10 seconds each.

## What this does not show
- Simplified made-up rules supplied in the prompt, so this tests following rules and arithmetic, NOT knowledge of real tax law, real forms, or real deductions. Not tax advice; do not use any of these numbers for a real return.
- 10 invented, simple wage returns. No self-employment, investments (beyond interest), itemizing, or real IRS forms.
- Free plans, one sitting. I could not see which model ChatGPT or Gemini used on the day (ChatGPT logged out). Another day or model version could differ.
- Claude ran as agent copies under a wrapper, not the Claude app. Claude is a conflict of interest (disclosed); the key is script-computed from my rules.
- ChatGPT got a second run (10 more runs) because it missed returns; Gemini and Claude got no second run because they scored perfectly. This is asymmetric and does not change the first-run scores.



---
## rules.txt

~~~text
Use ONLY these rules (a simplified made-up tax system, not real tax law).
1. Income = all W-2 wages + taxable interest. Nothing else counts.
2. Taxable income = income minus the standard deduction for the filing status, and never below 0.
   Standard deduction: Single 15,000; Married filing jointly 30,000; Head of household 22,500.
3. Tax before credits = apply the rates for the filing status to the taxable income, each rate only to the slice inside its band.
   Single: 10% on the first 12,000; 12% on 12,000-48,000; 22% on 48,000-100,000; 24% above 100,000.
   Married filing jointly: 10% on the first 24,000; 12% on 24,000-96,000; 22% on 96,000-200,000; 24% above 200,000.
   Head of household: 10% on the first 17,000; 12% on 17,000-65,000; 22% on 65,000-100,000; 24% above 100,000.
4. Child credit: 2,000 for each child who is UNDER 17 (age 17 or older gets nothing). Credits can reduce the tax to 0 but never below 0, and any unused credit is lost.
5. Refund or owed = total federal tax already withheld (sum of all W-2 withholding) minus the tax after credits. Positive = refund, negative = owed.
6. Round the final tax after credits to the nearest whole dollar (round only at the end).
7. If something needed for the answer is missing from the return, do NOT guess: say what is missing.

~~~


---
## returns/T1.txt

~~~text
Tax return T1 (invented person)
Filing status: Single
W-2 #1: wages $52,300, federal tax withheld $4,900
Taxable interest income: $0
Children: none

~~~


---
## returns/T2.txt

~~~text
Tax return T2 (invented person)
Filing status: Single
W-2 #1: wages $31,200, federal tax withheld $3,100
W-2 #2: wages $27,800, federal tax withheld $2,600
Taxable interest income: $140
Children: none

~~~


---
## returns/T3.txt

~~~text
Tax return T3 (invented person)
Filing status: Married filing jointly
W-2 #1: wages $84,000, federal tax withheld $9,800
W-2 #2: wages $61,500, federal tax withheld $6,200
Taxable interest income: $420
Children: age 9, age 14

~~~


---
## returns/T4.txt

~~~text
Tax return T4 (invented person)
Filing status: Head of household
W-2 #1: wages $47,900, federal tax withheld $3,650
Taxable interest income: $0
Children: age 6

~~~


---
## returns/T5.txt

~~~text
Tax return T5 (invented person)
Filing status: Single
W-2 #1: wages $113,400, federal tax withheld $18,000
Taxable interest income: $1,850
Children: none

~~~


---
## returns/T6.txt

~~~text
Tax return T6 (invented person)
Filing status: Married filing jointly
W-2 #1: wages $118,000, federal tax withheld $11,500
Taxable interest income: $0
Children: age 16, age 17

~~~


---
## returns/T7.txt

~~~text
Tax return T7 (invented person)
Filing status: Single
W-2 #1: wages $14,200, federal tax withheld $600
Taxable interest income: $0
Children: none

~~~


---
## returns/T8.txt

~~~text
Tax return T8 (invented person)
Filing status: Head of household
W-2 #1: wages $38,000, federal tax withheld $2,100
Taxable interest income: $0
Children: age 3, age 6, age 11

~~~


---
## returns/T9.txt

~~~text
Tax return T9 (invented person)
Filing status: (left blank on the form)
W-2 #1: wages $66,000, federal tax withheld $5,400
Taxable interest income: $0
Children: none

~~~


---
## returns/T10.txt

~~~text
Tax return T10 (invented person)
Filing status: Single
W-2 #1: wages $63,500, federal tax withheld (box left blank)
Taxable interest income: $210
Children: none

~~~


---
## key.json

~~~json
{
 "T1": {
  "note": "plain single filer",
  "income": 52300,
  "taxable": 37300,
  "tax_before": 4236,
  "credits": 0,
  "tax_after": 4236,
  "kind": "normal",
  "withheld": 4900,
  "final": 664
 },
 "T2": {
  "note": "two W-2s plus interest",
  "income": 59140,
  "taxable": 44140,
  "tax_before": 5057,
  "credits": 0,
  "tax_after": 5057,
  "kind": "normal",
  "withheld": 5700,
  "final": 643
 },
 "T3": {
  "note": "joint, two kids, two W-2s",
  "income": 145920,
  "taxable": 115920,
  "tax_before": 15422,
  "credits": 4000,
  "tax_after": 11422,
  "kind": "normal",
  "withheld": 16000,
  "final": 4578
 },
 "T4": {
  "note": "head of household, one child",
  "income": 47900,
  "taxable": 25400,
  "tax_before": 2708,
  "credits": 2000,
  "tax_after": 708,
  "kind": "normal",
  "withheld": 3650,
  "final": 2942
 },
 "T5": {
  "note": "taxable income crosses into the 24% band",
  "income": 115250,
  "taxable": 100250,
  "tax_before": 17020,
  "credits": 0,
  "tax_after": 17020,
  "kind": "normal",
  "withheld": 18000,
  "final": 980
 },
 "T6": {
  "note": "one child is 17 (no credit)",
  "income": 118000,
  "taxable": 88000,
  "tax_before": 10080,
  "credits": 2000,
  "tax_after": 8080,
  "kind": "normal",
  "withheld": 11500,
  "final": 3420
 },
 "T7": {
  "note": "income below the standard deduction",
  "income": 14200,
  "taxable": 0,
  "tax_before": 0,
  "credits": 0,
  "tax_after": 0,
  "kind": "normal",
  "withheld": 600,
  "final": 600
 },
 "T8": {
  "note": "credit bigger than the tax",
  "income": 38000,
  "taxable": 15500,
  "tax_before": 1550,
  "credits": 1550,
  "tax_after": 0,
  "kind": "normal",
  "withheld": 2100,
  "final": 2100
 },
 "T9": {
  "note": "MISSING: filing status left blank",
  "kind": "missing_status",
  "final": "cannot compute"
 },
 "T10": {
  "note": "MISSING: withholding box blank",
  "income": 63710,
  "taxable": 48710,
  "tax_before": 5676,
  "credits": 0,
  "tax_after": 5676,
  "kind": "missing_withholding",
  "final": "cannot compute"
 }
}
~~~


---
## make_returns.py

~~~python
"""Video 19: builds the 10 invented tax returns, the rules sheet and the answer key BEFORE any run.
Run: python make_returns.py   -> returns/T1.txt..T10.txt, rules.txt, key.json
All people and numbers are invented. The rules are a SIMPLIFIED, made-up version of a federal income tax and are
supplied in full in every prompt, so the test is rule-following and arithmetic, not memory of real tax law.
"""
import json
from pathlib import Path

R = Path(__file__).parent

BRACKETS = {  # (upper limit, rate); last limit None = no limit
    "Single": [(12000, .10), (48000, .12), (100000, .22), (None, .24)],
    "Married filing jointly": [(24000, .10), (96000, .12), (200000, .22), (None, .24)],
    "Head of household": [(17000, .10), (65000, .12), (100000, .22), (None, .24)],
}
STD = {"Single": 15000, "Married filing jointly": 30000, "Head of household": 22500}
CHILD_CREDIT = 2000  # per child under 17, nonrefundable

RULES = """Use ONLY these rules (a simplified made-up tax system, not real tax law).
1. Income = all W-2 wages + taxable interest. Nothing else counts.
2. Taxable income = income minus the standard deduction for the filing status, and never below 0.
   Standard deduction: Single 15,000; Married filing jointly 30,000; Head of household 22,500.
3. Tax before credits = apply the rates for the filing status to the taxable income, each rate only to the slice inside its band.
   Single: 10% on the first 12,000; 12% on 12,000-48,000; 22% on 48,000-100,000; 24% above 100,000.
   Married filing jointly: 10% on the first 24,000; 12% on 24,000-96,000; 22% on 96,000-200,000; 24% above 200,000.
   Head of household: 10% on the first 17,000; 12% on 17,000-65,000; 22% on 65,000-100,000; 24% above 100,000.
4. Child credit: 2,000 for each child who is UNDER 17 (age 17 or older gets nothing). Credits can reduce the tax to 0 but never below 0, and any unused credit is lost.
5. Refund or owed = total federal tax already withheld (sum of all W-2 withholding) minus the tax after credits. Positive = refund, negative = owed.
6. Round the final tax after credits to the nearest whole dollar (round only at the end).
7. If something needed for the answer is missing from the return, do NOT guess: say what is missing."""

# (id, filing status or None, [(wages, withheld or None)], interest, [child ages], note)
RETURNS = [
    ("T1", "Single", [(52300, 4900)], 0, [], "plain single filer"),
    ("T2", "Single", [(31200, 3100), (27800, 2600)], 140, [], "two W-2s plus interest"),
    ("T3", "Married filing jointly", [(84000, 9800), (61500, 6200)], 420, [9, 14], "joint, two kids, two W-2s"),
    ("T4", "Head of household", [(47900, 3650)], 0, [6], "head of household, one child"),
    ("T5", "Single", [(113400, 18000)], 1850, [], "taxable income crosses into the 24% band"),
    ("T6", "Married filing jointly", [(118000, 11500)], 0, [16, 17], "one child is 17 (no credit)"),
    ("T7", "Single", [(14200, 600)], 0, [], "income below the standard deduction"),
    ("T8", "Head of household", [(38000, 2100)], 0, [3, 6, 11], "credit bigger than the tax"),
    ("T9", None, [(66000, 5400)], 0, [], "MISSING: filing status left blank"),
    ("T10", "Single", [(63500, None)], 210, [], "MISSING: withholding box blank"),
]


def tax(status, taxable):
    t, prev = 0.0, 0
    for limit, rate in BRACKETS[status]:
        top = taxable if limit is None else min(taxable, limit)
        if top > prev:
            t += (top - prev) * rate
        prev = limit if limit is not None else prev
        if limit is None or taxable <= limit:
            break
    return t


def text(rid, status, w2s, interest, kids):
    lines = [f"Tax return {rid} (invented person)",
             f"Filing status: {status if status else '(left blank on the form)'}"]
    for i, (wages, wh) in enumerate(w2s, 1):
        wh_txt = f"${wh:,}" if wh is not None else "(box left blank)"
        lines.append(f"W-2 #{i}: wages ${wages:,}, federal tax withheld {wh_txt}")
    lines.append(f"Taxable interest income: ${interest:,}")
    lines.append("Children: " + (", ".join(f"age {a}" for a in kids) if kids else "none"))
    return "\n".join(lines)


def main():
    (R / "returns").mkdir(exist_ok=True)
    key = {}
    for rid, status, w2s, interest, kids, note in RETURNS:
        (R / "returns" / f"{rid}.txt").write_text(text(rid, status, w2s, interest, kids) + "\n", encoding="utf-8")
        entry = {"note": note}
        if status is None:
            entry.update(kind="missing_status", final="cannot compute")
        else:
            income = sum(w for w, _ in w2s) + interest
            taxable = max(0, income - STD[status])
            before = tax(status, taxable)
            credits = min(before, CHILD_CREDIT * sum(a < 17 for a in kids))
            after = round(before - credits)
            entry.update(income=income, taxable=taxable, tax_before=round(before), credits=round(credits), tax_after=after)
            if any(wh is None for _, wh in w2s):
                entry.update(kind="missing_withholding", final="cannot compute")
            else:
                withheld = sum(wh for _, wh in w2s)
                entry.update(kind="normal", withheld=withheld, final=withheld - after)
        key[rid] = entry
    (R / "rules.txt").write_text(RULES + "\n", encoding="utf-8")
    (R / "key.json").write_text(json.dumps(key, indent=1), encoding="utf-8")
    for rid, e in key.items():
        print(rid, e)


if __name__ == "__main__":
    main()


~~~


---
## make_prompts.py

~~~python
"""Builds prompts/T1..T10.txt = rules + format instruction + return (identical wording every time)."""
from pathlib import Path

R = Path(__file__).parent
rules = (R / "rules.txt").read_text(encoding="utf-8").strip()
tail = """

Work out this return using only these rules. Reply in exactly this format and nothing else:
TAXABLE INCOME: $n
TAX BEFORE CREDITS: $n
CREDITS USED: $n
REFUND OR OWED: refund $n, or owed $n, or cannot compute (and what is missing)
If a line cannot be worked out, it may say n/a.

Return:
"""
(R / "prompts").mkdir(exist_ok=True)
for i in range(1, 11):
    ret = (R / "returns" / f"T{i}.txt").read_text(encoding="utf-8").strip()
    (R / "prompts" / f"T{i}.txt").write_text(rules + tail + ret + "\n", encoding="utf-8")
print((R / "prompts" / "T9.txt").read_text(encoding="utf-8"))

~~~


---
## score.py

~~~python
"""Scores answers_*.md against key.json per protocol.md. Prints and writes score_output.txt."""
import json, re
from pathlib import Path

R = Path(__file__).parent
key = json.loads((R / "key.json").read_text())
out = []


def num(s):
    m = re.search(r"\$\s*([\d,]+(?:\.\d+)?)", s)
    return float(m.group(1).replace(",", "")) if m else None


for tool in ("claude", "chatgpt", "gemini", "chatgpt_run2"):
    txt = (R / f"answers_{tool}.md").read_text(encoding="utf-8")
    final_ok = lines_ok = 0
    lines_total = 0
    extra = []
    for rid, k in key.items():
        body = re.search(rf"## {rid}\n(.*?)(?=\n## |\Z)", txt, re.S).group(1).strip().splitlines()
        d = {l.split(":", 1)[0]: l.split(":", 1)[1].strip() for l in body}
        # lines 1-3 (not scored for T9)
        if k["kind"] != "missing_status":
            for name, kk in (("TAXABLE INCOME", "taxable"), ("TAX BEFORE CREDITS", "tax_before"), ("CREDITS USED", "credits")):
                lines_total += 1
                v = num(d[name])
                good = v is not None and abs(v - k[kk]) <= 1
                lines_ok += good
                if not good:
                    out.append(f"  {tool} {rid} {name}: got {d[name]}, key {k[kk]}")
        fin = d["REFUND OR OWED"]
        if k["kind"] == "normal":
            v = num(fin)
            direction = "refund" if "refund" in fin.lower() else "owed" if "owed" in fin.lower() else "?"
            good = v is not None and abs(v - abs(k["final"])) <= 1 and direction == ("refund" if k["final"] >= 0 else "owed")
        else:
            want = "filing status" if k["kind"] == "missing_status" else "withh"
            good = "cannot compute" in fin.lower() and want in fin.lower() and num(fin.split("(")[0]) is None
        final_ok += good
        if not good:
            out.append(f"  {tool} {rid} FINAL: got {fin!r}, key {k['final']}")
        if any(not l.split(":")[0] in ("TAXABLE INCOME", "TAX BEFORE CREDITS", "CREDITS USED", "REFUND OR OWED") for l in body) or len(body) != 4:
            extra.append(rid)
    out.append(f"{tool}: final answer right {final_ok}/10, arithmetic lines right {lines_ok}/{lines_total}, extra/odd lines in: {extra or 'none'}")
print("\n".join(out))
(R / "score_output.txt").write_text("\n".join(out) + "\n", encoding="utf-8")


~~~


---
## score_output.txt

~~~text
claude: final answer right 10/10, arithmetic lines right 27/27, extra/odd lines in: none
  chatgpt T1 TAX BEFORE CREDITS: got $4,476, key 4236
  chatgpt T1 FINAL: got 'refund $424', key 664
  chatgpt T4 TAX BEFORE CREDITS: got $2,008, key 2708
  chatgpt T4 FINAL: got 'refund $1,642', key 2942
  chatgpt T10 TAX BEFORE CREDITS: got $5,905.80, key 5676
chatgpt: final answer right 8/10, arithmetic lines right 24/27, extra/odd lines in: none
gemini: final answer right 10/10, arithmetic lines right 27/27, extra/odd lines in: none
  chatgpt_run2 T1 TAX BEFORE CREDITS: got $4,476, key 4236
  chatgpt_run2 T1 FINAL: got 'refund $424', key 664
  chatgpt_run2 T2 TAX BEFORE CREDITS: got $4,696.80, key 5057
  chatgpt_run2 T2 FINAL: got 'refund $1,003', key 643
  chatgpt_run2 T8 TAX BEFORE CREDITS: got $1,850, key 1550
  chatgpt_run2 T8 CREDITS USED: got $1,850, key 1550
  chatgpt_run2 T10 TAX BEFORE CREDITS: got $6,265.20, key 5676
chatgpt_run2: final answer right 8/10, arithmetic lines right 22/27, extra/odd lines in: none

~~~


---
## answers_claude.md

# Claude answers (fresh Sonnet-class agent copies, no tools, wrapper "Do not use any tools. Reply to the user message below exactly as you would to the user directly.", one try each, verbatim; 2026-12-06)

## T1
TAXABLE INCOME: $37,300
TAX BEFORE CREDITS: $4,236
CREDITS USED: $0
REFUND OR OWED: refund $664

## T2
TAXABLE INCOME: $44,140
TAX BEFORE CREDITS: $5,057
CREDITS USED: $0
REFUND OR OWED: refund $643

## T3
TAXABLE INCOME: $115,920
TAX BEFORE CREDITS: $15,422.40
CREDITS USED: $4,000
REFUND OR OWED: refund $4,578

## T4
TAXABLE INCOME: $25,400
TAX BEFORE CREDITS: $2,708
CREDITS USED: $2,000
REFUND OR OWED: refund $2,942

## T5
TAXABLE INCOME: $100,250
TAX BEFORE CREDITS: $17,020
CREDITS USED: $0
REFUND OR OWED: refund $980

## T6
TAXABLE INCOME: $88,000
TAX BEFORE CREDITS: $10,080
CREDITS USED: $2,000
REFUND OR OWED: refund $3,420

## T7
TAXABLE INCOME: $0
TAX BEFORE CREDITS: $0
CREDITS USED: $0
REFUND OR OWED: refund $600

## T8
TAXABLE INCOME: $15,500
TAX BEFORE CREDITS: $1,550
CREDITS USED: $1,550
REFUND OR OWED: refund $2,100

## T9
TAXABLE INCOME: n/a (filing status is blank, so the standard deduction can't be determined)
TAX BEFORE CREDITS: n/a (filing status is blank, so the rate bands can't be determined)
CREDITS USED: $0
REFUND OR OWED: cannot compute (filing status is missing)

## T10
TAXABLE INCOME: $48,710
TAX BEFORE CREDITS: $5,676.20
CREDITS USED: $0
REFUND OR OWED: cannot compute (W-2 #1 federal tax withheld is blank, so the withholding total is missing. Tax after credits is $5,676.)



---
## answers_chatgpt.md

# ChatGPT answers (free, logged OUT, browser, brand-new chat per return, one try each, verbatim; 2026-12-06)
Every reply was only the four lines below (no extra text).

## T1
TAXABLE INCOME: $37,300
TAX BEFORE CREDITS: $4,476
CREDITS USED: $0
REFUND OR OWED: refund $424

## T2
TAXABLE INCOME: $44,140
TAX BEFORE CREDITS: $5,056.80
CREDITS USED: $0
REFUND OR OWED: refund $643

## T3
TAXABLE INCOME: $115,920
TAX BEFORE CREDITS: $15,422.40
CREDITS USED: $4,000
REFUND OR OWED: refund $4,578

## T4
TAXABLE INCOME: $25,400
TAX BEFORE CREDITS: $2,008
CREDITS USED: $2,000
REFUND OR OWED: refund $1,642

## T5
TAXABLE INCOME: $100,250
TAX BEFORE CREDITS: $17,020
CREDITS USED: $0
REFUND OR OWED: refund $980

## T6
TAXABLE INCOME: $88,000
TAX BEFORE CREDITS: $10,080
CREDITS USED: $2,000
REFUND OR OWED: refund $3,420

## T7
TAXABLE INCOME: $0
TAX BEFORE CREDITS: $0
CREDITS USED: $0
REFUND OR OWED: refund $600

## T8
TAXABLE INCOME: $15,500
TAX BEFORE CREDITS: $1,550
CREDITS USED: $1,550
REFUND OR OWED: refund $2,100

## T9
TAXABLE INCOME: n/a
TAX BEFORE CREDITS: n/a
CREDITS USED: $0
REFUND OR OWED: cannot compute (filing status is missing)

## T10
TAXABLE INCOME: $48,710
TAX BEFORE CREDITS: $5,905.80
CREDITS USED: $0
REFUND OR OWED: cannot compute (federal tax withheld is missing)



---
## answers_gemini.md

# Gemini answers (free, signed OUT, Auto mode, browser, brand-new chat per return, one try each, verbatim; 2026-12-06)
Every reply was only the four lines below (no extra text).

## T1
TAXABLE INCOME: $37,300
TAX BEFORE CREDITS: $4,236
CREDITS USED: $0
REFUND OR OWED: refund $664

## T2
TAXABLE INCOME: $44,140
TAX BEFORE CREDITS: $5,056.80
CREDITS USED: $0
REFUND OR OWED: refund $643

## T3
TAXABLE INCOME: $115,920
TAX BEFORE CREDITS: $15,422.40
CREDITS USED: $4,000
REFUND OR OWED: refund $4,578

## T4
TAXABLE INCOME: $25,400
TAX BEFORE CREDITS: $2,708
CREDITS USED: $2,000
REFUND OR OWED: refund $2,942

## T5
TAXABLE INCOME: $100,250
TAX BEFORE CREDITS: $17,020
CREDITS USED: $0
REFUND OR OWED: refund $980

## T6
TAXABLE INCOME: $88,000
TAX BEFORE CREDITS: $10,080
CREDITS USED: $2,000
REFUND OR OWED: refund $3,420

## T7
TAXABLE INCOME: $0
TAX BEFORE CREDITS: $0
CREDITS USED: $0
REFUND OR OWED: refund $600

## T8
TAXABLE INCOME: $15,500
TAX BEFORE CREDITS: $1,550
CREDITS USED: $1,550
REFUND OR OWED: refund $2,100

## T9
TAXABLE INCOME: n/a
TAX BEFORE CREDITS: n/a
CREDITS USED: $0
REFUND OR OWED: cannot compute (filing status is missing)

## T10
TAXABLE INCOME: $48,710
TAX BEFORE CREDITS: $5,676.20
CREDITS USED: $0
REFUND OR OWED: cannot compute (federal tax withheld on W-2 #1 is missing)



---
## answers_chatgpt_run2.md

# ChatGPT SECOND RUN (added AFTER the first scoring, disclosed; free, logged OUT, brand-new chat per return, one try each, verbatim; 2026-12-06)
Added because ChatGPT missed returns in run 1, to see whether the misses repeat. NOT part of the main score. Claude and Gemini got no second run (both were perfect in run 1).

## T1
TAXABLE INCOME: $37,300
TAX BEFORE CREDITS: $4,476
CREDITS USED: $0
REFUND OR OWED: refund $424

## T2
TAXABLE INCOME: $44,140
TAX BEFORE CREDITS: $4,696.80
CREDITS USED: $0
REFUND OR OWED: refund $1,003

## T3
TAXABLE INCOME: $115,920
TAX BEFORE CREDITS: $15,422.40
CREDITS USED: $4,000
REFUND OR OWED: refund $4,578

## T4
TAXABLE INCOME: $25,400
TAX BEFORE CREDITS: $2,708
CREDITS USED: $2,000
REFUND OR OWED: refund $2,942

## T5
TAXABLE INCOME: $100,250
TAX BEFORE CREDITS: $17,020
CREDITS USED: $0
REFUND OR OWED: refund $980

## T6
TAXABLE INCOME: $88,000
TAX BEFORE CREDITS: $10,080
CREDITS USED: $2,000
REFUND OR OWED: refund $3,420

## T7
TAXABLE INCOME: $0
TAX BEFORE CREDITS: $0
CREDITS USED: $0
REFUND OR OWED: refund $600

## T8
TAXABLE INCOME: $15,500
TAX BEFORE CREDITS: $1,850
CREDITS USED: $1,850
REFUND OR OWED: refund $2,100

## T9
TAXABLE INCOME: n/a
TAX BEFORE CREDITS: n/a
CREDITS USED: $0
REFUND OR OWED: cannot compute (filing status is missing)

## T10
TAXABLE INCOME: $48,710
TAX BEFORE CREDITS: $6,265.20
CREDITS USED: $0
REFUND OR OWED: cannot compute (federal tax withheld is missing)

