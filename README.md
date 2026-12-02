# Meta AI Coding Interview: How the 60-Minute CoderPad Round Works, Which AI Models You Can Use, and How to Prepare (What Meta Actually Scores, and Why Unfinished Candidates Still Got Offers)

Since October 2025, Meta has been replacing one of the two coding rounds in its engineering onsite with a format it calls AI-enabled coding: 60 minutes in CoderPad, a small multi-file codebase you have never seen, and an AI assistant available the entire time. An internal Meta message laid out the reasoning. The round is "more representative of the developer environment that our future employees will work in," and it also "makes LLM-based cheating less effective."

Two findings surprise candidates who research this round. Meta states outright that it is "not an interview about how well you use AI," and multiple candidates who never reached the final stage still received offers. Below is the full format, the conflicting reports on which models you actually get, how scoring works, and a prep order matched to what the round really tests.

> **Quick takeaways**
> - **Format:** 60 minutes in CoderPad with a built-in AI assistant. You inherit a small codebase, then fix failing tests, implement a feature, and optimize it across staged checkpoints.
> - **Where it sits:** it replaces one coding round in the SWE onsite. A separate, non-AI LeetCode-style round is still part of the same loop.
> - **Scoring:** problem solving, code understanding, verification and debugging, technical communication. Prompting skill is not a scored dimension.
> - **Prep order:** Meta's free practice CoderPad first, then code-reading reps, then algorithm fundamentals. If the fundamentals are rusty, 👉 [check AlgoMonster's pattern-based interview prep](https://algo.monster?fpr=li69), which targets exactly that layer.

## What changed, and where the round sits in your onsite

The old coding rounds were two LeetCode-style algorithm questions, often recognizable from the Meta-tagged problem lists. The new round keeps the time pressure but starts you inside an existing project and hands you an assistant.

Candidates from E5 up to E7, plus M2 engineering managers, have reported going through it. One recent SWE Product candidate described the full onsite as one AI coding round, one non-AI coding round ("more LeetCodey"), one system design round, and one behavioral round. A January 2026 guide from a major prep site expects the format to cover all SWE roles through 2026, so treat it as the default assumption for any Meta engineering onsite you schedule now.

|  | Traditional coding round | AI-enabled coding round |
| --- | --- | --- |
| Setup | Blank file and a problem statement | Multi-file codebase you didn't write |
| Questions | Often found on Meta-tagged LeetCode lists | Fix bugs, implement a feature, optimize it |
| AI access | None | Chat panel with a model picker; varies by pad |
| Typing | All code is yours | Still all yours, since the AI can't edit files |
| Passing | Complete the problems | Reasoning counts even when you run out of time |

## Inside the pad: three panels, and an AI that can't touch your files

You work in a three-panel CoderPad layout: file explorer on the left, editor in the middle, AI assistant plus problem instructions on the right. The assistant sees everything in your editor, so there is nothing to copy-paste. It can only respond in the chat, though. Every line that ends up in the codebase, you typed or pasted yourself.

The project is where most of the difficulty lives. Expect a handful of files with existing classes, data models, and utility logic, none of it written by you. Reported setups include Python projects (a requirements.txt, a main.py entry point, modules like utils.py) and Java Maven projects with JUnit tests. One real onsite used main.py, test.py, solve.py, utils.py, and a data/ folder of text files, and asked the candidate to find something special inside that data.

Small interface details have cost people time, so know them before the clock starts:

- Saving with Cmd+S reruns the code automatically.
- The dropdown for "run tests" vs. "run main" keeps your last selection.
- The Program Output panel doesn't clear between runs, and it won't auto-scroll back down after you scroll up.

Meta gives every candidate a free practice CoderPad through its Careers Portal, with a sample problem called "the puzzle." Use it. One E7 candidate said the main benefit was that he "wasn't surprised in the interview." Fair warning: the puzzle is harder than the real questions, to the point of resembling a known hard optimization problem, so a bad result there is not a verdict on you.

## The phases: fix bugs first, optimize last

After a 5-6 minute orientation from the interviewer, you have roughly 50 minutes of working time, and most pads run three stages.

**Phase 1 is code comprehension and bug fixing.** You read the codebase, run the tests, fix what fails, and usually walk through complexity. AI rules here vary more than anywhere else in the loop. Some interviewers announce "no AI for this part." Some pads require the first checkpoint AI-free and open things up afterward. Others leave it entirely to your judgment.

**Phase 2 is implementation**, and it is substantial. Candidates describe it as harder than a medium LeetCode problem, with an estimated 120+ lines of code expected. Problems seen so far include a BFS maze with directional gates controlling traversal, and maximizing unique characters across a set of words.

**Phase 3 is optimization**, and the test data is built to expose blind spots. In one substring problem, one data file was full of short words (where a trie wins) while another had few but extremely long words (where a greedy approach ran faster). Candidates who recognized the tradeoff and explained it scored well, even without implementing both versions.

Stage counts aren't fixed. One E5 infrastructure candidate described having to speed-run four stages instead of three. And completion is not the pass bar. One candidate's summary: "I ran out of time on phase 3 and still cleared my onsite." Meta scores your reasoning along the way, not just the finished artifact.

## Which AI models you actually get

This is the least settled part of the format, and prep articles contradict each other because the pads genuinely differ.

One prep site's January 2026 guide lists GPT-4o mini, GPT-5, Claude Sonnet 4 and 4.5, Claude Haiku 3.5 and 4.5, Gemini 2.5 Pro, and Llama 4 Maverick as options. A candidate who took the round says the picker only offered lightweight foundation models: o4-mini, Claude Haiku, and Llama 4 Maverick, with "no fancy claude sonnet 4.5 model for this round." Hello Interview reports that models can be switched mid-interview and suggests picking the strongest one available; some of its candidates found GPT-5 too slow for interview pacing and defaulted to Claude.

Practically, model availability seems to depend on the pad, the role, and the week. Check your own practice CoderPad instead of anyone's list, and prepare for the model to be weaker than what you use day to day. Candidates who did well compensated with prompt precision, which matters more when the assistant is Haiku-class.

## How Meta scores the round

Meta's stated evaluation covers four dimensions: Problem Solving (clarifying the problem, reasoning through open-ended questions), Code Development and Understanding (building on an unfamiliar codebase and improving its quality), Verification and Debugging (finding errors and proving the solution meets requirements), and Technical Communication (explaining reasoning, asking questions, absorbing feedback). The official framing adds that this is "not prompt engineering."

There's also this, straight from Meta's guidance:

> "Some candidates won't use the AI at all and perform amazingly, while others will use it a lot and also do well. Use it at whatever level you are comfortable with. You will still need to understand the underlying code, which helps with progressing through the interview."

So the assistant is never mandatory. The risk sits at the other extreme. One candidate who has also sat on the interviewer's side put it bluntly: "I have been on the side of the interviewer and have failed candidates for using LLM as a crutch for everything."

## Where the AI helps, and where it failed an E7

The assistant is genuinely good at mechanical work: boilerplate, standard data structure implementations (tries, heaps, graphs), complexity calculations, helper functions, summarizing a long function you just inherited, and spotting integration points between files.

It is weak at exactly what this round is built around: finding the core optimization insight, solving a problem end to end, and reliably locating bugs. Its output can hallucinate, miss edge cases, or land on a suboptimal approach, so treat every response as a draft to review rather than an answer to paste.

One E7 candidate learned this the hard way. Claude Sonnet had "worked brilliantly in practice," but on a straightforward maze traversal problem, the kind Sonnet normally handles easily, it kept producing if-statements in the wrong order. He prompted it repeatedly, then gave up on the AI entirely and wrote the code himself.

## Prompting patterns that separated offers from rejections

The candidates with offers steered the AI with their own approach instead of asking it for wholesale solutions. An E5 who got the offer described her loop: "I would tell the AI, let's just create the core logic first. I would say, for now I want to start from a very basic single function so I can review it easily." She stated her intent before each prompt and confirmed the output before moving on.

A few concrete patterns from people who've been through it:

- Opening move on an unfamiliar codebase: ask the AI for a one-line comment on each core function, or a short bullet list of what each key function does.
- Good delegation: have the AI generate two implementations, then benchmark them against different input profiles. Interviewers noticed this one.
- Bad prompts: "what is the answer" or "find and fix the bug." Handing over the whole problem is the usage Meta is least impressed by, and it collides with all four scoring dimensions.
- Expect tests with "?" placeholders. You're meant to predict the expected output yourself, a direct check on code comprehension.

## How to prepare, in the order that matters

Start with Meta's practice CoderPad until the layout, the test runner, and the chat panel feel boring. Then work on the skill this round uniquely tests: dropping into a multi-file codebase you didn't write and making safe changes. Candidates who skipped the reading phase called it their biggest regret. One E7 jumped straight into a solution because the interviewer said "let's run the test" and later said he should have stepped back and read everything first; another burned time on type casting errors that reading the data models upfront would have caught. Five minutes of reading saves fifteen of debugging.

Then go back to fundamentals, because they decide Phase 1 and Phase 3. Knowing that a problem is a graph traversal and that BFS finds shortest paths on unweighted edges, or that a trie beats a greedy scan on short-word data, is what the interviewer is listening for. That same pattern recognition carries the separate non-AI round, which is still a plain algorithm interview. If that layer is rusty, 👉 [see how AlgoMonster maps problems to patterns](https://algo.monster?fpr=li69); the platform is organized around that mapping rather than random problem grinding, which fits this onsite well.

If you want a second sandbox that mimics the format, Hello Interview runs a free AI-coding practice question. Between Meta's official pad and one external mock, most candidates had seen everything the interface could throw at them.

## A real onsite, ticket by ticket

One SWE Product candidate (most of those roles are in Menlo Park) shared a full account. His codebase was main.py, test.py, solve.py, and utils.py, plus a data/ directory of text files full of words.

Ticket 1: two of the four unit tests in utils.py were failing, and the fixes turned out to be minor logic errors, found with debug prints. Ticket 2: implement a stubbed function in solve.py that finds a subset of words meeting a certain property. He aligned requirements with the interviewer first, which let him write one good prompt for Claude Haiku 3.5 and get a passing implementation in one or two shots.

Then came the kicker. The interviewer asked for the time and space complexity of his solution. It was exponential. He attempted an improvement, produced something that looked better but wasn't correct in all cases, and moved on. The interviewer later revealed the underlying problem was NP-complete. "Most candidates don't notice that," was the comment. Extra parts of the question existed, gated behind one-shotting the complexity answer. He still called it the most realistic interview he'd done, P/NP theory aside.

## Frequently asked questions

**Do I have to use the AI?**
No. Meta says candidates who never touch it can do "amazingly." Use it where it saves time and skip it where you're faster, which for most people means boilerplate yes, core logic no.

**Can you fail this round by overusing the AI?**
Yes. Interviewers watch for the crutch pattern, and at least one has failed candidates for it. A useful self-test: could you explain and defend every line in the editor right now? If not, stop generating and start reading.

**Do I need to finish all three phases?**
No. Multiple candidates who ran out of time in the final phase got offers. Narrate your approach and tradeoffs as you go, since that is what gets scored when the clock beats you.

**Is the LeetCode-style round gone?**
No. The onsite still includes a non-AI coding round, reported as more LeetCode-flavored, plus system design and behavioral rounds in most loops. One prep resource can serve both rounds: 👉 [drill your weakest patterns on AlgoMonster](https://algo.monster?fpr=li69).

**Who gets this round?**
It launched in October 2025 and has been reported by candidates from E5 to E7 and M2, with prep sites expecting full SWE rollout through 2026. Details have shifted month to month, so confirm your loop composition with your recruiter.

## If your onsite is coming up

Spend your first prep hour in Meta's practice CoderPad rather than on new algorithm material. If your fundamentals are sharp, code-reading reps plus one mock in the format cover the rest. If they're not, fix that first, because complexity questions show up in both Phase 1 and the optimization stage: 👉 [start with AlgoMonster's pattern-first prep](https://algo.monster?fpr=li69) and work through any pattern you can't name on sight.

Two checks before interview day: confirm which models your own practice pad offers, since availability shifts and public lists conflict, and confirm with your recruiter that your loop includes the AI round, which replaces one coding round instead of adding a fifth. Then walk in expecting a weaker model than your work setup, an unfamiliar codebase, and an interviewer who cares more about your reasoning than your prompt library. The offers went to candidates who did exactly that, even when the clock ran out.
