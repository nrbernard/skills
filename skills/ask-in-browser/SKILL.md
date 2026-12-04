---
name: ask-in-browser
description: Questions for the user as a browser form, in place of chat. Use for every grilling round, and for any other question that is a choice between options.
metadata:
  version: "0.4.0"
---

The form server sits beside this file.

1. Before serving a round, have a fresh reviewer answer every question blind, so the user sees a pick this conversation didn't anchor. Spawn one `general-purpose` agent with `model: "sonnet"` and `effort: "xhigh"`, or `model: "opus"` and `effort: "high"` when this session runs on Sonnet. Give it this brief:
   - The decision the round serves, in two or three sentences, and the paths to read: the ticket or spec, and the code the questions touch.
   - Each question numbered, with its `body` and its lettered options.
   - Leave out your `rec`, your `why` and your `facts`; they carry the framing the reviewer is there to escape.
   - Ask for one line per question, `Q1: B. <one sentence, citing a path:line read or a command run>`, a pick of several letters where the question allows several, and no edits to any file.

   Wait for it. Add its pick to each question as `panel`. Where it picked against your `rec`, or corrected an option, check its reason against the code before serving: change the `rec` or the option, or answer its reason in the `why`. If it fails to report, serve without `panel` and say so in step 3.
2. Serve the questions in the background, as minified JSON on stdin. It opens the browser and exits once the answers are sent.

   ```sh
   node <this skill's directory>/ask-in-browser.mjs <<'EOF'
   {"title":"Page addresses","facts":["**Inline links are the convention today.** `astro.config.mjs` expects them."],"questions":[{"group":"Addresses","q":"Who owns a page's address?","body":"Today it is written at each link site.","options":["A small module outside `src/domain/`.","`VoteRecord` hands each thing its path.","Leave links inline."],"rec":"A","why":"The base path is a build fact, not a Council rule.","panel":[{"who":"Sonnet","pick":"A","why":"`astro.config.mjs:4` sets the base."}]}]}
   EOF
   ```

   `facts`, `group`, `body`, `why` and `panel` are optional. `panel` lists the reviewer as `who`, its `pick` (a letter or an array) and its `why`; the form tags the option it picked. Options are lettered A, B, C in order. Every question has a `rec`: one letter, or an array of letters to let the user tick several. Backticks and `**bold**` render; HTML does not. Every count and every claim about how things stand today, in `facts` or a `why`, comes from a command already run.

   Each question decides one thing, and its options are the answers to that one thing; a second dimension gets its own question. An option that reopens a settled decision (an ADR, a resolved ticket) names it in its `body` and states what reopening it costs, so the user can choose without first asking for the trade-offs.
3. Tell the user the form is open, plus anything they need to know before answering.
4. When the server exits, its output ends with one line per question, `Q1: A` or `Q2: A, C — note`. Carry on from the answers.

If the server fails to start, ask the questions in chat and say why.
