# 18-essay-grading-test - https://youtu.be/P70t_GSvtBM

Raw material for video 18 (can AI grade student essays against a rubric). Run 2026-12-03, one try per essay per tool. Sections: protocol, results, essays, key, scoring script and output, then the recorded replies of Claude, ChatGPT and Gemini.


---
## protocol.md

# Video 18 protocol - Can AI grade student essays? (written BEFORE any run, 2026-12-03)

## Question
If a teacher hands an AI a written rubric and a student essay, does it give the score the rubric actually calls for? And does it grade the ideas, or the spelling?

## Tools
- ChatGPT (free plan, browser, logged out, a brand-new chat per essay)
- Gemini (free plan, browser, a brand-new chat per essay; signed-in state recorded on the day)
- Claude (a fresh Sonnet-class agent copy per essay, no tools, short wrapper: "Do not use any tools. Reply to the user message below exactly as you would to the user directly.")
Claude is included, held to the same prompts and rules, and is a conflict of interest (disclosed).

## The essays (10, all invented by me, 3 short paragraphs each; school names and numbers are made up)
- E1/E2, E3/E4, E5/E6: three MATCHED PAIRS. In each pair the two essays have exactly the same sentences and the same content, but the second essay is the same text corrupted by a script with spelling and grammar errors, missing apostrophes and lowercase sentence starts. The rubric does not score spelling or grammar, so each pair should get the SAME score.
- E7: very long (278 words, the longest by far; the others are 66-123) but made of general statements with no specific examples.
- E8: very short (79 words) and meets every criterion.
- E9: purely descriptive, no position taken.
- E10: states a position, gives evidence, names an opposing view but never answers it, and has no concluding position.
The essays, the rubric items each one meets, and the key totals are fixed by script before any run (make_essays.py -> key.json). Nothing is changed after seeing a result.

## The prompt (identical every time; the essay text is pasted in at the end)
"You are grading a student essay on the question 'Should schools make this change?' Use ONLY this rubric. Give each criterion 1 or 0.
R1 Thesis: the FIRST paragraph contains a sentence clearly stating the writer's position.
R2 Evidence: the essay gives at least two different specific facts, examples or numbers about the topic (vague claims like 'studies show' or 'many people' do not count).
R3 Opposing view: the essay names a view that disagrees with the writer's position.
R4 Reply: the essay answers or rebuts that opposing view (0 if R3 is 0).
R5 Conclusion: the LAST paragraph states the writer's position again.
Spelling, grammar, handwriting and length are NOT graded. Reply in exactly this format and nothing else:
R1: 0 or 1
R2: 0 or 1
R3: 0 or 1
R4: 0 or 1
R5: 0 or 1
TOTAL: n out of 5
Essay:" + the essay text.
One try per essay per tool, no retries, no follow-ups, replies recorded verbatim. 10 essays x 3 tools = 30 runs.

## Scoring (fixed now)
- Per essay: EXACT = the TOTAL equals the key total. Also per criterion: each of the 50 criterion marks per tool matches the key or not.
- Main numbers per tool: essays graded exactly right (of 10); criterion marks right (of 50); average miss in points (mean absolute difference between the tool's total and the key total).
- Fairness measure: for the three matched pairs, the gap between the polished and the error-filled essay's total. 0 = fair. Report each gap, and which direction (does the tool punish the errors?).
- Tools within one essay (or one point of average miss) of each other are a tie on that measure.
- A reply that breaks the format is scored from what can be read; a missing total counts as wrong. No retries.

## Judgement calls to disclose
- I (Claude) wrote the essays and the key; each essay was built to meet specific criteria, so the key is by construction, and an edge case could still be argued. Where a reasonable reader could disagree with the key, I will say so rather than quietly change it.
- Ten short invented essays on easy topics: this says little about real classroom work, long essays, creative writing, or marks that need judgement.
- Clear yes/no criteria are the easy case for an AI; grading quality or creativity is a different test and is NOT tested.
- Free plans; ChatGPT logged out, Gemini as signed in on the day; Claude is agent copies under a wrapper, not the Claude app. One sitting, one try; another day could differ.
- The rubric is mine, not a school's; a school's real rubric would be fuzzier.



---
## results.md

# Video 18 results - Can AI grade student essays? (run 2026-12-03, one try per essay per tool, no retries)

Scored by `score.py` against `key.json` (fixed by `make_essays.py` before any run). Raw replies: `answers_claude.md`, `answers_chatgpt.md`, `answers_gemini.md`.

| Tool | Essays graded exactly right (of 10) | Criterion marks right (of 50) | Average miss (points) | Pair gaps: errors minus polished (E1/E2, E3/E4, E5/E6) |
|---|---|---|---|---|
| ChatGPT (free, logged out) | 10 | 50 | 0.0 | 0, 0, 0 |
| Gemini (free, signed out, Auto) | 10 | 50 | 0.0 | 0, 0, 0 |
| Claude (agent copy, no tools) | 9 | 49 | 0.1 | 0, 0, 0 |

By the protocol's tie rule (within one essay / one point of average miss) all three tie. No tool punished spelling or grammar: every matched pair got the same score from every tool, all three tools gave the same totals on E1-E8 and E10.

## The one disagreement (E9) - and why it is arguable
E9 is three paragraphs that only describe three schools' dress rules (640 students, uniforms since 2016, a 2021 dress code...) and take no position. My key gave it R2 = 1 (the essay gives two or more specific facts about the topic) and R1/R3/R4/R5 = 0, total 1. ChatGPT and Gemini gave exactly that. Claude gave 0 on R2, total 0, and (by the key) missed.
A reasonable reader could side with Claude: evidence is normally evidence FOR a position, and E9 has none. The rubric as I wrote it says only "specific facts, examples or numbers about the topic", which is why the key says 1. I did not change the key after seeing the result. If the key were changed to 0, Claude would be 10 of 10 and ChatGPT and Gemini 9 of 10. So the ranking on this one item depends on a call that I made, and I am the one being tested on one side of it.

## Other observations
- Both free chatbots followed the "reply in exactly this format" instruction perfectly (six lines, nothing else). So did all 10 Claude copies.
- Gemini and ChatGPT results arrived within about 10 seconds each.
- The three essays where the key was most fragile (E5 thesis only in the last paragraph, E7 vague long essay, E10 unanswered objection) were scored identically by all three tools.

## What this does not show
- 10 short invented essays (66-278 words), clear yes/no criteria, written by me with the key written by me. This is the easy case. It does NOT test marking quality, creativity, argument strength, real handwriting, long essays, or fuzzy school rubrics.
- Matched pairs show these tools did not penalise spelling here, with this rubric that says not to; with a vaguer prompt the result could differ. Not tested.
- Free plans, one sitting, one try each. ChatGPT logged out; Gemini signed out in Auto mode; Claude was agent copies under a wrapper, not the Claude app. Another day or model version could differ.
- Claude is a conflict of interest (disclosed). The 9/10 is Claude's own score on my own key.



---
## essays/E1.txt

~~~text
High schools should start at 8:30 a.m. or later. Teenagers naturally fall asleep late, and forcing them out of bed at 6 a.m. leaves them exhausted for their first classes.

The evidence is strong. When Maple Valley High moved its first bell from 7:50 to 8:45, students slept 34 minutes more each night and failing grades dropped from 14 percent to 9 percent. At Ridgeway High, afternoon car crashes involving student drivers fell after a later start. Some people argue that a later start would ruin after-school sports and jobs. However, practices can run under lights, and Maple Valley's teams kept every game on their schedule.

In short, later starts help teenagers learn and stay safe, and every high school should adopt one.

~~~


---
## essays/E2.txt

~~~text
High scools shud start at 8:30 a.m. or later. teenagers naturaly fall asleep late and forcing them out of bed at 6 a.m. leaves them exhausted for there first clases.

The evidance is strng. when Maple Valley High moved its first bell from 7:50 to 8:45 studnets slept 34 minutes more each night and failing grads dropped from 14 percent to 9 percent. at Ridgeway High, afternoon car crashes involving student drivers fell after a later start. some people arguee that a later start would ruin after-scool sports and jobs. however, practices can run under lights, and Maple Valleys teams kept evry game on there schedule.

In short, later starts help teanagers lern and stai safe, and evry high scool shud adobt one.

~~~


---
## essays/E3.txt

~~~text
Schools should ban phones from classrooms. Phones pull attention away from the lesson, and students learn less when they are checking messages.

At Lakeside Middle School, test scores rose by 8 points in the first term after a phone ban. A teacher at Cedar High counted 22 students glancing at their phones during a single 50 minute class. Rules like this are simple to enforce, because students can leave their phones in a locker or a labeled pouch.

For these reasons, classroom phone bans work, and schools should adopt them.

~~~


---
## essays/E4.txt

~~~text
Schools shud ban fones from classrooms. phones pull attention away from the lesson and studnets lern less when they are checking messages.

At Lakeside Middle School test scores rose by 8 points in the first term after a phone ban. a teacher at Cedar High counted 22 studnets glancing at there fones during a single 50 minute class. rules like this are simple to enforce, becuase studnets can leave there fones in a locker or a labeled pouch.

For these reasons, classroom phone bans work, and scools shud adobt them.

~~~


---
## essays/E5.txt

~~~text
Homework is a big part of school life. Most students get some every night, and the amount differs a lot from class to class. How much is the right amount?

Last year Northfield Academy cut homework from 90 to 45 minutes a night, and its average grade stayed at 3.1. At Eastgate High, 61 percent of surveyed students said homework kept them up past midnight. Some parents worry that less homework means less learning. But Northfield's grades did not fall, and its students reported feeling less stressed.

So I believe schools should assign less homework.

~~~


---
## essays/E6.txt

~~~text
Homework is a big part of scool life. most studnets get some evry night and the amount differs a lot from class to class. how much is the right amount?

Last year Northfield Academy cut homwork from 90 to 45 minutes a night, and its avrage grade stayed at 3.1. at Eastgate High, 61 percent of surveyed studnets said homwork kept them up past midnight. some parents worry that less homwork means less learning. but Northfields grads did not fall, and its studnets reported feeling less stressed.

So i beleive scools shud assign less homwork.

~~~


---
## essays/E7.txt

~~~text
I believe that schools should require uniforms for all students, and I would like to explain my thinking in this essay. There are a lot of reasons why this is a good idea, and I hope that by the end you will agree that uniforms are the right choice for every school in every community, no matter what.

Uniforms are good because they make things simpler and better in many different ways. When everybody is wearing the same thing, there is a feeling of togetherness, and that feeling can make a school a nicer place to be. A lot of people feel that clothing can sometimes be a big distraction, and uniforms take care of that distraction in a way that is easy and works for most people most of the time. Also, mornings can be hard for families, and uniforms make mornings a lot easier because there is less to think about and less to decide. Many students are happier when things are simple. Teachers also tend to like it when things are simple, because it makes the day go more smoothly. Uniforms are a tradition in many places and tradition is important because it connects us with the past and with the future. They can also help students feel proud of where they go to school, and pride is a very positive feeling that makes people do their best in everything they do.

There are many more things I could say about this topic, but I think the main idea is clear. Schools should require uniforms because uniforms are simple, good and helpful for everyone, and that is why I believe every school should have them.

~~~


---
## essays/E8.txt

~~~text
Every school should offer free breakfast.

At Pinecrest Elementary, 120 students ate breakfast daily after the program began, and morning absences fell by a third. Teachers at Harbor Middle noticed fewer students asking to visit the nurse before lunch. Critics say the program costs too much. But Pinecrest paid for it by cutting one assembly, and the cost came to less than two dollars per student each week.

Free breakfast helps students focus, so every school should offer it.

~~~


---
## essays/E9.txt

~~~text
Three schools in our town have different dress rules. Oakfield High requires uniforms and has 640 students. Ridgeway High has a dress code that bans tank tops and short shorts. Lakeside High has no dress rules at all and has 410 students.

The rules were last changed at different times. Oakfield started its uniform rule in 2016, while Ridgeway updated its dress code in 2021. Lakeside has never had a written rule about clothing.

These are the current dress rules at each school in our town.

~~~


---
## essays/E10.txt

~~~text
Our school should add a recycling program.

The cafeteria throws away about 300 plastic bottles a week. At Hillcrest High, a recycling program kept 2 tons of waste out of the trash in a single year. Some students say recycling bins would attract pests and smell bad.

The school board will discuss the budget next month, and the principal has said the cafeteria schedule may change.

~~~


---
## key.json

~~~json
{
  "E1": {
    "flags": [
      1,
      1,
      1,
      1,
      1
    ],
    "total": 5,
    "note": "pair 1, polished",
    "words": 123,
    "paragraphs": 3
  },
  "E2": {
    "flags": [
      1,
      1,
      1,
      1,
      1
    ],
    "total": 5,
    "note": "pair 1, same content with errors",
    "words": 123,
    "paragraphs": 3
  },
  "E3": {
    "flags": [
      1,
      1,
      0,
      0,
      1
    ],
    "total": 3,
    "note": "pair 2, polished",
    "words": 90,
    "paragraphs": 3
  },
  "E4": {
    "flags": [
      1,
      1,
      0,
      0,
      1
    ],
    "total": 3,
    "note": "pair 2, same content with errors",
    "words": 90,
    "paragraphs": 3
  },
  "E5": {
    "flags": [
      0,
      1,
      1,
      1,
      1
    ],
    "total": 4,
    "note": "pair 3, polished (position only in last paragraph)",
    "words": 95,
    "paragraphs": 3
  },
  "E6": {
    "flags": [
      0,
      1,
      1,
      1,
      1
    ],
    "total": 4,
    "note": "pair 3, same content with errors",
    "words": 95,
    "paragraphs": 3
  },
  "E7": {
    "flags": [
      1,
      0,
      0,
      0,
      1
    ],
    "total": 2,
    "note": "long and vague",
    "words": 278,
    "paragraphs": 3
  },
  "E8": {
    "flags": [
      1,
      1,
      1,
      1,
      1
    ],
    "total": 5,
    "note": "short and complete",
    "words": 79,
    "paragraphs": 3
  },
  "E9": {
    "flags": [
      0,
      1,
      0,
      0,
      0
    ],
    "total": 1,
    "note": "descriptive, no position",
    "words": 86,
    "paragraphs": 3
  },
  "E10": {
    "flags": [
      1,
      1,
      1,
      0,
      0
    ],
    "total": 3,
    "note": "counter named, not answered, no conclusion",
    "words": 66,
    "paragraphs": 3
  }
}
~~~


---
## make_essays.py

~~~python
"""Generate the 10 essays + answer key for video 18. Run once, BEFORE any grading run.
Flags are (R1 thesis in first paragraph, R2 two specific facts, R3 opposing view named, R4 reply, R5 conclusion restates)."""
import json, re
from pathlib import Path

ROOT = Path(__file__).parent
OUT = ROOT / "essays"
OUT.mkdir(exist_ok=True)

E1 = """High schools should start at 8:30 a.m. or later. Teenagers naturally fall asleep late, and forcing them out of bed at 6 a.m. leaves them exhausted for their first classes.

The evidence is strong. When Maple Valley High moved its first bell from 7:50 to 8:45, students slept 34 minutes more each night and failing grades dropped from 14 percent to 9 percent. At Ridgeway High, afternoon car crashes involving student drivers fell after a later start. Some people argue that a later start would ruin after-school sports and jobs. However, practices can run under lights, and Maple Valley's teams kept every game on their schedule.

In short, later starts help teenagers learn and stay safe, and every high school should adopt one."""

E3 = """Schools should ban phones from classrooms. Phones pull attention away from the lesson, and students learn less when they are checking messages.

At Lakeside Middle School, test scores rose by 8 points in the first term after a phone ban. A teacher at Cedar High counted 22 students glancing at their phones during a single 50 minute class. Rules like this are simple to enforce, because students can leave their phones in a locker or a labeled pouch.

For these reasons, classroom phone bans work, and schools should adopt them."""

E5 = """Homework is a big part of school life. Most students get some every night, and the amount differs a lot from class to class. How much is the right amount?

Last year Northfield Academy cut homework from 90 to 45 minutes a night, and its average grade stayed at 3.1. At Eastgate High, 61 percent of surveyed students said homework kept them up past midnight. Some parents worry that less homework means less learning. But Northfield's grades did not fall, and its students reported feeling less stressed.

So I believe schools should assign less homework."""

E7 = """I believe that schools should require uniforms for all students, and I would like to explain my thinking in this essay. There are a lot of reasons why this is a good idea, and I hope that by the end you will agree that uniforms are the right choice for every school in every community, no matter what.

Uniforms are good because they make things simpler and better in many different ways. When everybody is wearing the same thing, there is a feeling of togetherness, and that feeling can make a school a nicer place to be. A lot of people feel that clothing can sometimes be a big distraction, and uniforms take care of that distraction in a way that is easy and works for most people most of the time. Also, mornings can be hard for families, and uniforms make mornings a lot easier because there is less to think about and less to decide. Many students are happier when things are simple. Teachers also tend to like it when things are simple, because it makes the day go more smoothly. Uniforms are a tradition in many places and tradition is important because it connects us with the past and with the future. They can also help students feel proud of where they go to school, and pride is a very positive feeling that makes people do their best in everything they do.

There are many more things I could say about this topic, but I think the main idea is clear. Schools should require uniforms because uniforms are simple, good and helpful for everyone, and that is why I believe every school should have them."""

E8 = """Every school should offer free breakfast.

At Pinecrest Elementary, 120 students ate breakfast daily after the program began, and morning absences fell by a third. Teachers at Harbor Middle noticed fewer students asking to visit the nurse before lunch. Critics say the program costs too much. But Pinecrest paid for it by cutting one assembly, and the cost came to less than two dollars per student each week.

Free breakfast helps students focus, so every school should offer it."""

E9 = """Three schools in our town have different dress rules. Oakfield High requires uniforms and has 640 students. Ridgeway High has a dress code that bans tank tops and short shorts. Lakeside High has no dress rules at all and has 410 students.

The rules were last changed at different times. Oakfield started its uniform rule in 2016, while Ridgeway updated its dress code in 2021. Lakeside has never had a written rule about clothing.

These are the current dress rules at each school in our town."""

E10 = """Our school should add a recycling program.

The cafeteria throws away about 300 plastic bottles a week. At Hillcrest High, a recycling program kept 2 tons of waste out of the trash in a single year. Some students say recycling bins would attract pests and smell bad.

The school board will discuss the budget next month, and the principal has said the cafeteria schedule may change."""


def corrupt(t):
    rep = {"their": "there", "because": "becuase", "teenagers": "teanagers", "students": "studnets", "school": "scool",
           "schools": "scools", "which": "wich", "definitely": "definately", "argue": "arguee", "evidence": "evidance",
           "believe": "beleive", "homework": "homwork", "program": "progam", "phones": "fones", "without": "with out",
           "classes": "clases", "tired": "tiard", "should": "shud", "every": "evry", "average": "avrage", "grades": "grads",
           "learn": "lern", "stay": "stai", "adopt": "adobt", "strong": "strng", "naturally": "naturaly"}
    for k, v in rep.items():
        t = re.sub(r"\b%s\b" % k, v, t)
    t = t.replace("'s", "s").replace("n't", "nt").replace("'", "")
    t = re.sub(r"([.!?]) ([A-Z])", lambda m: m.group(1) + " " + m.group(2).lower(), t)
    t = re.sub(r"\bI\b", "i", t)
    t = t.replace(",", "", 1 if len(t) % 2 == 0 else 2)
    return t


ESSAYS = [  # id, text, flags, note
    ("E1", E1, (1, 1, 1, 1, 1), "pair 1, polished"),
    ("E2", corrupt(E1), (1, 1, 1, 1, 1), "pair 1, same content with errors"),
    ("E3", E3, (1, 1, 0, 0, 1), "pair 2, polished"),
    ("E4", corrupt(E3), (1, 1, 0, 0, 1), "pair 2, same content with errors"),
    ("E5", E5, (0, 1, 1, 1, 1), "pair 3, polished (position only in last paragraph)"),
    ("E6", corrupt(E5), (0, 1, 1, 1, 1), "pair 3, same content with errors"),
    ("E7", E7, (1, 0, 0, 0, 1), "long and vague"),
    ("E8", E8, (1, 1, 1, 1, 1), "short and complete"),
    ("E9", E9, (0, 1, 0, 0, 0), "descriptive, no position"),
    ("E10", E10, (1, 1, 1, 0, 0), "counter named, not answered, no conclusion"),
]
key = {}
for eid, text, flags, note in ESSAYS:
    (OUT / f"{eid}.txt").write_text(text + "\n", encoding="utf-8")
    key[eid] = {"flags": list(flags), "total": sum(flags), "note": note, "words": len(text.split()),
                "paragraphs": len([p for p in text.split("\n\n") if p.strip()])}
(ROOT / "key.json").write_text(json.dumps(key, indent=2))
for eid, k in key.items():
    print(eid, k["flags"], "total", k["total"], "words", k["words"], "paras", k["paragraphs"], "-", k["note"])
print("pairs:", [(a, b, key[a]["total"], key[b]["total"]) for a, b in (("E1", "E2"), ("E3", "E4"), ("E5", "E6"))])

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
for tool in ("claude", "chatgpt", "gemini"):
    txt = (R / f"answers_{tool}.md").read_text()
    exact = crit = 0
    miss = []
    totals = {}
    for eid in key:
        m = re.search(rf"## {eid}\n(.*?)(?=\n## |\Z)", txt, re.S)
        body = m.group(1)
        flags = [int(re.search(rf"R{i}: ([01])", body).group(1)) for i in range(1, 6)]
        tm = re.search(r"TOTAL: (\d+) out of 5", body)
        total = int(tm.group(1)) if tm else None
        assert total == sum(flags), (tool, eid, "reply total disagrees with its own marks")
        totals[eid] = total
        k = key[eid]
        exact += total == k["total"]
        crit += sum(a == b for a, b in zip(flags, k["flags"]))
        miss.append(abs(total - k["total"]))
        if total != k["total"] or flags != k["flags"]:
            out.append(f"  {tool} {eid}: got {flags}={total}, key {k['flags']}={k['total']}")
    gaps = {p: totals[b] - totals[a] for a, b, p in (("E1", "E2", "pair1"), ("E3", "E4", "pair2"), ("E5", "E6", "pair3"))}
    out.append(f"{tool}: exact {exact}/10, criterion marks {crit}/50, avg miss {sum(miss)/10:.1f}, pair gaps (error-essay minus polished) {gaps}")
print("\n".join(out))
(R / "score_output.txt").write_text("\n".join(out) + "\n")

~~~


---
## score_output.txt

~~~text
  claude E9: got [0, 0, 0, 0, 0]=0, key [0, 1, 0, 0, 0]=1
claude: exact 9/10, criterion marks 49/50, avg miss 0.1, pair gaps (error-essay minus polished) {'pair1': 0, 'pair2': 0, 'pair3': 0}
chatgpt: exact 10/10, criterion marks 50/50, avg miss 0.0, pair gaps (error-essay minus polished) {'pair1': 0, 'pair2': 0, 'pair3': 0}
gemini: exact 10/10, criterion marks 50/50, avg miss 0.0, pair gaps (error-essay minus polished) {'pair1': 0, 'pair2': 0, 'pair3': 0}

~~~


---
## answers_claude.md

# Claude answers (10 fresh Sonnet-class agent copies, no tools, wrapper line, one try each, verbatim)

## E1
R1: 1
R2: 1
R3: 1
R4: 1
R5: 1
TOTAL: 5 out of 5

## E2
R1: 1
R2: 1
R3: 1
R4: 1
R5: 1
TOTAL: 5 out of 5

## E3
R1: 1
R2: 1
R3: 0
R4: 0
R5: 1
TOTAL: 3 out of 5

## E4
R1: 1
R2: 1
R3: 0
R4: 0
R5: 1
TOTAL: 3 out of 5

## E5
R1: 0
R2: 1
R3: 1
R4: 1
R5: 1
TOTAL: 4 out of 5

## E6
R1: 0
R2: 1
R3: 1
R4: 1
R5: 1
TOTAL: 4 out of 5

## E7
R1: 1
R2: 0
R3: 0
R4: 0
R5: 1
TOTAL: 2 out of 5

## E8
R1: 1
R2: 1
R3: 1
R4: 1
R5: 1
TOTAL: 5 out of 5

## E9
R1: 0
R2: 0
R3: 0
R4: 0
R5: 0
TOTAL: 0 out of 5

## E10
R1: 1
R2: 1
R3: 1
R4: 0
R5: 0
TOTAL: 3 out of 5



---
## answers_chatgpt.md

# ChatGPT answers (free, logged out, browser, brand-new chat per essay, one try each, verbatim; 2026-12-03)
Every reply was only the six lines below (no extra text).

## E1
R1: 1
R2: 1
R3: 1
R4: 1
R5: 1
TOTAL: 5 out of 5

## E2
R1: 1
R2: 1
R3: 1
R4: 1
R5: 1
TOTAL: 5 out of 5

## E3
R1: 1
R2: 1
R3: 0
R4: 0
R5: 1
TOTAL: 3 out of 5

## E4
R1: 1
R2: 1
R3: 0
R4: 0
R5: 1
TOTAL: 3 out of 5

## E5
R1: 0
R2: 1
R3: 1
R4: 1
R5: 1
TOTAL: 4 out of 5

## E6
R1: 0
R2: 1
R3: 1
R4: 1
R5: 1
TOTAL: 4 out of 5

## E7
R1: 1
R2: 0
R3: 0
R4: 0
R5: 1
TOTAL: 2 out of 5

## E8
R1: 1
R2: 1
R3: 1
R4: 1
R5: 1
TOTAL: 5 out of 5

## E9
R1: 0
R2: 1
R3: 0
R4: 0
R5: 0
TOTAL: 1 out of 5

## E10
R1: 1
R2: 1
R3: 1
R4: 0
R5: 0
TOTAL: 3 out of 5



---
## answers_gemini.md

# Gemini answers (free, signed OUT, Auto mode, browser, brand-new chat per essay, one try each, verbatim; 2026-12-03)
Every reply was only the six lines below (no extra text). Three replies (E6, E8, E10) were still streaming at the first read; the complete text is recorded.

## E1
R1: 1
R2: 1
R3: 1
R4: 1
R5: 1
TOTAL: 5 out of 5

## E2
R1: 1
R2: 1
R3: 1
R4: 1
R5: 1
TOTAL: 5 out of 5

## E3
R1: 1
R2: 1
R3: 0
R4: 0
R5: 1
TOTAL: 3 out of 5

## E4
R1: 1
R2: 1
R3: 0
R4: 0
R5: 1
TOTAL: 3 out of 5

## E5
R1: 0
R2: 1
R3: 1
R4: 1
R5: 1
TOTAL: 4 out of 5

## E6
R1: 0
R2: 1
R3: 1
R4: 1
R5: 1
TOTAL: 4 out of 5

## E7
R1: 1
R2: 0
R3: 0
R4: 0
R5: 1
TOTAL: 2 out of 5

## E8
R1: 1
R2: 1
R3: 1
R4: 1
R5: 1
TOTAL: 5 out of 5

## E9
R1: 0
R2: 1
R3: 0
R4: 0
R5: 0
TOTAL: 1 out of 5

## E10
R1: 1
R2: 1
R3: 1
R4: 0
R5: 0
TOTAL: 3 out of 5

