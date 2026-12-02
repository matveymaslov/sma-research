# Draw it first: why our coding agents can't build a screen nobody has seen

*A note from building SMA (Self-Mending Automation), a personal orchestrator for AI agents. The code is closed. The ideas, the numbers and what is not proven yet are here.*

![The route: plan, drawing, contract, a person's yes, then build and check](fig0-the-route.png)

---

Here's how most agent-built features go. You write a plan. The agent writes code. The first time you see the thing is when it's finished: the layout has drifted, the error state is a blank box, and every fix now means unpicking finished work. Six months later nobody remembers why it looks the way it does.

We changed the order. Between the plan and the code there's now a design stage. The agent draws the work first. A person confirms the exact drawing they saw. Only then does anything get built.

### 1. First, a drawing

If the work changes a screen, the agent draws the screen. If there's no screen, it draws the machinery instead: the parts, the path a request takes, the states it moves through.

Before it draws, it writes down what the person does on that screen, what they arrive with and what they leave with. The drawing answers that sentence, not the agent's taste.

### 2. A contract you can check

Next to the drawing sits a contract: a list of points you can check, not adjectives. Every screen has its states: empty, loading, error, success, unavailable. The words on the screen are the real words, never placeholders. Text contrast is at least 4.5:1, focus is visible, and the screen works at 320 px wide.

A beautiful drawing without its error state is still unfinished.

### 3. Different jobs, different agents

The agent that drew it doesn't get to approve it. Before the design is frozen, the builder says whether it can be built at all. A separate check judges the result. And the person confirms exactly the version they were shown, pinned by a hash. If the drawing changes afterwards, the confirmation no longer counts. No agent can say yes on the person's behalf.

### 4. The project's own taste

Every project has a canon: its type sizes, its spacing steps, the voice of its buttons. If the agent can't read the project's canon, the work stops. It doesn't quietly fall back to a default. A drawing judged by the wrong canon looks exactly like one judged by the right one, and that's why a silent fallback is the worst outcome.

### 5. Checked in a real browser

After the build, the page opens in a real browser at every width. It's checked for overlapping text, content spilling out of its box, broken line wraps and sideways scrolling. Before-and-after screenshots sit side by side. Every check has three answers: passed, failed, or not measured. “Not measured” never counts as a pass.

### 6. Motion only where it means something

A separate animator adds movement only where it carries meaning. Durations come from the project's budget, not from whatever looks fun that day. An interface shouldn't turn into a cartoon.

### What happened when we ran it for real

We ran the whole route live on a small test project, a pantry ledger. The task: the stock report should also exist as a web page, for screen and print.

The first thing the run caught was our own mistake. The machine decided no drawing was needed: it recognised only Russian words for “the screen changes”, and only our own folder layout. We ticked “drawing needed” by hand, and we have since fixed the classifier.

![One page in four states: with stock movements, with none, with a file that cannot be read, and printed](fig1-four-states.png)

Then the agent drew one page in four states: with stock movements, with none, with a file that can't be read, and printed. It used the project's own canon and labelled the result “Sketch, not checked”. Handing in the drawing moved the contract to a new version, so both earlier confirmations reset. A yes to an older version doesn't carry over.

I looked at the sketch and said yes. The yes is tied to that exact showing.

The page was built. A separate verifier ran 97 tests, 18 of them new, and then broke the new page on purpose in five different ways. The tests caught all five. It also wrote down what it didn't like. One finding: a file holding only unreadable lines shows the “no movements” message, and that message isn't true. That's what you want from a check: it found where our own empty state could lie.

The work was accepted and merged, with the drawing stored next to it.

![What the live run caught](fig2-the-live-run.png)

### Six months later

When someone asks why the page looks the way it does, a file in the task's folder answers: the drawing, the contract and who said yes to which version. Nobody has to remember.
