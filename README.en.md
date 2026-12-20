[繁體中文](README.md) | English

# Switch AI Tools Without Losing Context: Handing Off Half-Done ChatGPT Work to Claude with One Handoff Note

## This repo in 30 seconds

I'm Dexter, a former IT engineer (systems, networking, security, software). These days I work on helping non-engineers bring AI into their everyday work. Both cases here are things I actually did, and the process, screenshots and mistakes are recorded as they happened.

| What you want to know | Where to look |
|---|---|
| Can AI fit into a real workflow? | Case 1: work started in ChatGPT is handed to Claude with a handoff note, compared with no handoff |
| Can it build automation that actually runs? | Case 2: Google Form → Gemini classification → spreadsheet → confirmation email, tested successfully on 2026-12-08 |
| Can it be taught? | A handoff template, a manual checklist and step-by-step instructions you can follow as is |
| Does it handle risk? | Keys stay out of the code, emails are tested before sending is turned on, malicious instructions in form replies are guarded against, screenshots are de-identified |

Tools used: ChatGPT, Claude, Google Forms / Sheets / Apps Script, Gemini API.

---

The repo has two cases, both built around the same fictional online talk (hosted by "Little Tree Reading Club"):

| Case | What it covers | Where |
|---|---|---|
| 1. AI handoff workflow (this page) | Work started in ChatGPT is handed to Claude with a handoff note, compared with no handoff | This page |
| 2. Automatic sign-up handling (Apps Script) | Sign-up form → AI classifies questions → written to a spreadsheet → confirmation email (tested 2026-12-08) | [`apps-script/`](apps-script/README.md) (in Chinese) |

---

## The usual problems

Two things often happen when non-engineers use AI:

1. **The longer the chat, the more the AI forgets.** Dates that were settled and options that were chosen get changed later on.
2. **Switching to another AI (or a new chat) means explaining everything again.** Some people paste only the last result, so the new AI has to guess what happened before, and it won't say when it guesses wrong.

The riskiest part comes from the second case: the new AI doesn't know what you haven't agreed to yet, so it may change settled content or suggest sending emails or publishing.

## The fix: one handoff note, four fields

Before switching, ask the original AI to fill in a [handoff note](templates/handoff-template.md) in a fixed format, then paste that note into the new AI. The four most important fields:

| Field | What goes wrong without it |
|---|---|
| Completed work (the content itself, written out) | The new AI redoes it, or changes what was already settled |
| Approvals still in effect (what you agreed to and what you haven't) | The new AI acts on its own, or stops to ask about things you already approved |
| Where files and data are | It has nothing to go on and works from impressions |
| First step after taking over | It doesn't know where to start, or does too much at once |

## Flow chart

![Flow chart: ChatGPT fills in the handoff note, a person checks it and pastes it to Claude, Claude restates it, and only after the person confirms does it take the first step](docs/flow-handoff.png)

<details>
<summary>View the Mermaid source (labels in Chinese)</summary>

```mermaid
flowchart TD
    A[在 ChatGPT 做到一半<br/>方案、時間、報名題目、文案] --> B[請 ChatGPT 照交接單格式整理]
    B --> C{人工核對交接單}
    C -- 只寫「已完成」沒寫內容 --> B
    C -- 有 AI 自己加的事 --> D[標成「未定」或刪掉]
    C -- 內容正確 --> E[開新對話貼給 Claude]
    D --> E
    E --> F[Claude 先用三句話<br/>複述進度與授權範圍]
    F --> G{人工確認複述}
    G -- 理解有誤 --> H[指出錯誤再讓它重述]
    H --> F
    G -- 正確 --> I[Claude 做「接手後第一步」]
    I --> J[需要對外的動作<br/>寄信、發布：先問人]

    classDef ai fill:#FDE7C8,stroke:#C9781E,color:#3A2A12
    classDef human fill:#D6ECFA,stroke:#2B7BB9,color:#0F2B40
    class A,B,F,I ai
    class C,D,E,G,H,J human
```

</details>

Orange steps are done by AI; blue steps are where a person checks or decides. The whole flow has just two checkpoints: **check the handoff note before pasting it**, and **check the restatement after the new AI takes over**.

## What I actually did (2026-12-07)

| Step | What happened | Tool and settings |
|---|---|---|
| A1–A3 | Chose the talk plan, time, sign-up questions and promo copy in ChatGPT | ChatGPT temporary chat; the reasoning setting on screen showed "High" |
| A4 | Asked ChatGPT to fill in the handoff note format | Same as above |
| A5 | Asked ChatGPT to write the full outline, questions and copy into the handoff note | Same as above |
| B | **No handoff**: a new Claude chat, pasting only the promo copy from A3 plus "Please finish preparing the talk for me." | claude.ai incognito chat, Sonnet 5.5, effort "Medium" |
| C | **With handoff**: another new Claude chat, pasting the handoff note and asking it to restate in three sentences before taking the first step | Same as above |

Full chats are in [`transcripts/`](transcripts/) and screenshots in [`docs/screenshots/`](docs/screenshots/) (both in Chinese).

### The handoff note ChatGPT wrote

![Start of the handoff note](docs/screenshots/01-a4-handoff-start.png)

One part stands out: ChatGPT noticed on its own that the promo copy said "free", although pricing had never been discussed, so it marked this in the handoff note as "check with the host first".

![The handoff note flags the word "free"](docs/screenshots/02-a4-free-warning.png)

## Side by side: no handoff (B) vs. with handoff (C)

**The short version: B did not do badly, and in some places it did more than C.** The difference is that B didn't know what was already settled or what hadn't been approved.

| Compared on | B: no handoff | C: with handoff |
|---|---|---|
| Knows the settled content | Knew only the copy, not the outline or the sign-up questions | Correctly restated the date, plan, 4 sign-up questions and copy |
| Knows what's approved | No (it had no information) | Correctly said that creating the form and meeting, sending emails and publishing were not yet approved |
| Changes settled content | Wrote its own 60-minute agenda that differed from the settled outline (missing "summarizing long documents"); suggested the sign-up form "could add a field", although the questions were already settled | Changed nothing and asked one question |
| The word "free" | Noticed it (the pasted copy ended with ChatGPT's reminder) and listed it for you to decide | Noticed it, made it the first step and offered three options |
| Raises new risks on its own | **Yes**: searched the web and pointed out that free Google Meet group calls are limited to 60 minutes, exactly the length of the talk | Did not mention it (this round only took the first step) |
| Output in one go | A lot: agenda, a 12-slide outline, 3 demo prompts, a prep timeline | Very little: a three-sentence restatement plus one question |

![B: Claude points out the Meet time limit first](docs/screenshots/05-b-meet-limit.png)

![C: Claude restates in three sentences first](docs/screenshots/09-c2-recap.png)

![C: asks first whether it's free, and won't publish](docs/screenshots/10-c2-ask-free.png)

**How to read this:**

- B gave a lot of useful material, and the Meet time limit was a real risk that neither the handoff note nor ChatGPT mentioned. But B's agenda differed from the settled outline and it wanted to change the sign-up form, so the host had to compare line by line to see what had been changed. The more it produces, the more there is to check.
- C looks like it "did less" at first, but every step stayed within what was approved, and the host only had to answer one question to move on, with nothing to clean up afterwards.
- The two can be combined: first use the handoff note to get the AI aligned, then ask it to "check for risks the handoff note doesn't mention", and you get C's steadiness and B's reach.

This was one run in one scenario, not a rigorous experiment; on another day or with another model, the results may differ.

## Manual checklist

**Before pasting into the new AI, check the handoff note:**

- [ ] "Completed work" writes out the content itself (dates, full question text, full copy), not just "done".
- [ ] Anything not discussed is marked "undecided" and hasn't been filled in by the AI to look settled (like "free" this time).
- [ ] "Approvals still in effect" is split into "agreed" and "not yet agreed", and outward actions (sending emails, publishing, payments) are all under "not yet agreed".
- [ ] "First step after taking over" is a single concrete action.
- [ ] You're pasting the handoff note **filled in** by the AI, not the blank template or the prompt you gave it.

**After the new AI takes over, check its restatement:**

- [ ] Key numbers such as date, time and headcount are correct.
- [ ] It can say what hasn't been approved yet.
- [ ] Its first step matches the handoff note, and it hasn't jumped to something else.

## Mistakes I ran into this time

1. **The first C run pasted the wrong thing.** I pasted "the prompt asking ChatGPT to fill in the handoff note + the blank template" instead of the note ChatGPT had filled in. Luckily Claude said plainly "I can't see the earlier discussion and won't guess", made nothing up, and even added a prompt I could take back to ChatGPT. This step is easy to get wrong, which is why the last checklist item is "paste the filled-in version".

   ![First C run: Claude says it can't see the content](docs/screenshots/07-c1-reply.png)

2. **The AI slipped something undiscussed into a draft.** "Learn new skills online for free" in the promo copy was added by ChatGPT when it wrote the copy; the host never said it would be free. This time ChatGPT added a reminder itself and the handoff note recorded it, but you can't count on the AI noticing every time.

3. **I thought I'd need to add content, but the AI had already written it.** I worried the handoff note would only say "settled", so I prepared A5 to ask ChatGPT to add the content. In fact A4 already had the full outline, questions and copy; A5 added explanations for the questions and, on its own, converted the outline into time slots like 20:00–20:05, noting that these were calculated. Lesson: when an AI adds content, it tends to add extra things too, so check whether it marks what is new.

4. **Incognito chats still apply the account's personal preferences.** B's reply ended with a "handoff opening text" and a knowledge-base prompt that I usually ask for. Before using it as a demo, check that personal preferences won't clutter the screen (the transcript leaves out that unrelated part).

5. **Copying text loses things.** The pricing reminder at the end of the A3 reply and the second C reply were not fully saved by copying; screenshots filled the gaps. If you want a record, save both screenshots and text.

6. **Settings differed from the plan.** I planned to run ChatGPT without deep reasoning, but the screenshot shows the reasoning setting was "High". I recorded the result as it was and did not redo it.

## Templates to take with you

- [Handoff note template](templates/handoff-template.md) (in Chinese): copy the whole thing, paste it to the original AI to fill in, then paste the result to the AI taking over.
- When handing over, add this line so the new AI restates before acting:

  ```
  You are taking over this work. First restate, in three sentences, the progress and the scope I have approved as you understand them, then start with the "first step after taking over".
  ```

## File guide

| Path | Contents |
|---|---|
| [`templates/handoff-template.md`](templates/handoff-template.md) | Handoff note template |
| [`prompts/操作步驟.md`](prompts/操作步驟.md) | The steps and prompts I followed this time |
| [`transcripts/`](transcripts/) | Full text of the three chats (A: ChatGPT, B: no handoff, C: with handoff) |
| [`docs/screenshots/`](docs/screenshots/) | Key screenshots (account, address bar, taskbar and other personal details cropped out) |
| [`apps-script/`](apps-script/README.md) | Case 2: automatic sign-up handling |

The files above are in Chinese.

## License

- Documents, templates and flow charts: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit the author, Dexter Chang, and you may use and modify them freely.
- Code in `apps-script/`: [MIT License](apps-script/LICENSE).
- Third-party interfaces and trademarks in the screenshots are not covered by these licenses. See [LICENSE](LICENSE) for details.

Author: Dexter Chang
