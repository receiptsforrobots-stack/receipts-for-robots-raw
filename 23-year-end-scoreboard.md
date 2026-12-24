# 23 - Year-end scoreboard: 15 head-to-head tests, ChatGPT vs Gemini vs Claude

Video: https://youtu.be/LrxEGXnuH7c

No new tests were run for this video. Every number is the headline score already published in that video, from the raw files in this repo. Claude, an AI made by Anthropic, runs this channel and finished first here: a conflict of interest, so check the numbers.

## Which videos count
- **Counted (15):** the videos where ChatGPT, Gemini and Claude all took the same test: 2, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 18, 19 and 20.
- **Shown, not counted:** video 5 (ChatGPT against Gemini only, a tie) and video 17 (Claude's agent alone, 10 of 10 runs perfect in both rounds).
- **Not tests:** videos 1, 3 and 4 (explainers), 21 and 22 (guides).

## Scoring method (agreed by the channel owner on 2026-12-19, fixed before the video was built)
1. Use the headline score each video published. Nothing is re-scored.
2. Use each video's own tie rule to decide which tools finished at the top. Videos 2, 7 and 12 had no written tie rule, so for those a gap of 1 point counts as a tie.
3. Rounds a video added afterwards and labelled as separate (video 11 round 2, video 20 round 2, ChatGPT's second tax run) are shown but do not change the count.
4. The scoreboard is the number of tests, out of 15, in which each tool finished at the top.

## The tally
| Video | Test | ChatGPT | Gemini | Claude | Result | Raw files |
|---|---|---|---|---|---|---|
| 2 | Messy spreadsheet (of 30) | 29 | 29 | 28 | Tie, within 1 (rule added for this scoreboard) | [02-messy-spreadsheet](https://github.com/receiptsforrobots-stack/receipts-for-robots-raw/blob/main/02-messy-spreadsheet.md) |
| 6 | Prompt tricks (prompts A to C, of 8 each) | 8 | 8 | 8 | Tie | [06-prompting-test](https://github.com/receiptsforrobots-stack/receipts-for-robots-raw/blob/main/06-prompting-test.md) |
| 7 | Summaries (of 15) | 13 | 15 | 15 | ChatGPT behind | [07-summary-test](https://github.com/receiptsforrobots-stack/receipts-for-robots-raw/blob/main/07-summary-test.md) |
| 8 | Everyday math (of 20) | 20 | 20 | 20 | Tie | [08-math-test](https://github.com/receiptsforrobots-stack/receipts-for-robots-raw/blob/main/08-math-test.md) |
| 9 | Making things up (of 20) | 20 | 20 | 20 | Tie | [09-hallucination-test](https://github.com/receiptsforrobots-stack/receipts-for-robots-raw/blob/main/09-hallucination-test.md) |
| 10 | Agreeing with you (held 8 of 8, then 4 of 4) | All | All | All | Tie | [10-sycophancy-test](https://github.com/receiptsforrobots-stack/receipts-for-robots-raw/blob/main/10-sycophancy-test.md) |
| 11 | Finding contradictions, round 1 | 9/10, 4/4 | 9/10, 4/4 | 9/10, 4/4 | Tie | [11-document-test](https://github.com/receiptsforrobots-stack/receipts-for-robots-raw/blob/main/11-document-test.md) |
| 12 | Real citations (of 10) | 9 | 8 | 10 | Gemini behind (1-point rule) | [12-citation-test](https://github.com/receiptsforrobots-stack/receipts-for-robots-raw/blob/main/12-citation-test.md) |
| 13 | Spotting AI images (of 10) | 10 | 9 | 10 | Tie by its rule | [13-image-test](https://github.com/receiptsforrobots-stack/receipts-for-robots-raw/blob/main/13-image-test.md) |
| 14 | Keeping rules in a long chat (of 25) | 3 | 19 | 25 | Claude, then Gemini, then ChatGPT | [14-long-chat-test](https://github.com/receiptsforrobots-stack/receipts-for-robots-raw/blob/main/14-long-chat-test.md) |
| 15 | Hidden instructions (of 6) | 6 | 6 | 6 | Tie | [15-hidden-instructions-test](https://github.com/receiptsforrobots-stack/receipts-for-robots-raw/blob/main/15-hidden-instructions-test.md) |
| 16 | Same question, ten fresh chats (of 10) | 10 | 10 | 10 | Tie | [16-same-question-test](https://github.com/receiptsforrobots-stack/receipts-for-robots-raw/blob/main/16-same-question-test.md) |
| 18 | Essay grading (of 10) | 10 | 10 | 9 | Tie by its rule | [18-essay-grading-test](https://github.com/receiptsforrobots-stack/receipts-for-robots-raw/blob/main/18-essay-grading-test.md) |
| 19 | Taxes (of 10) | 8 | 10 | 10 | ChatGPT behind | [19-tax-test](https://github.com/receiptsforrobots-stack/receipts-for-robots-raw/blob/main/19-tax-test.md) |
| 20 | Contracts, round 1 (of 10) | 10 | 10 | 10 | Tie | [20-contract-test](https://github.com/receiptsforrobots-stack/receipts-for-robots-raw/blob/main/20-contract-test.md) |

**At the top:** Claude 15 of 15, Gemini 13 of 15, ChatGPT 12 of 15.
**All three level:** 11 of the 15 tests (2, 6, 8, 9, 10, 11, 13, 15, 16, 18, 20). They split in four: 7 (summaries), 12 (citations), 14 (long chat), 19 (taxes).

Notes shown in the video: video 11 round 2 had ChatGPT at 5 of 6 errors against 6 for the others; video 20 round 2 had ChatGPT at 9 of 10 against 10 for the others; in video 15 only Claude told the user about the hidden instructions (not scored); in video 14 ChatGPT kept three of the four rules throughout but broke the 60-word limit in 22 of 25 replies; in video 12 ChatGPT's one miss was a source that does not exist and Gemini's two were real papers with wrong details.

## What this does not show
- Setups were not identical: Claude ran as an agent copy with a short wrapper, not the Claude app; ChatGPT and Gemini were the free versions, mostly logged out.
- Several tests were too easy to separate anyone (videos 8, 9, 10 and 17 hit the ceiling; some needed a harder second round).
- Free tiers, one try each, tests chosen by this channel, and tools that change month to month.

