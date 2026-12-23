# Can your agent forget? Ours said "erased completely"

*A short note from building SMA (Self-Mending Automation), a personal orchestrator for AI agents. The code is closed. The places, the test and what is not finished are here.*

> **In short.** Everybody builds how an agent remembers. We checked whether ours can forget. Our erase command said "erased completely". In one day, four readers in a row found places where the words could still be. With a reading of the night job and the author's own search, and each kind counted once, that makes 20 kinds of places. A memory is not one file: almost every helper that makes it easier to find makes a copy. Here are the map, a test with one invented sentence that you can start on Monday, and the answer an erase should give. Our own repair is under way, not finished.

---

## What happened

Our agent keeps its lessons as small notes. Earlier issues covered [which of them it always sees](../2026-10-28-what-goes-into-the-memory-core/README.md) and [how it finds the rest](../2026-11-05-agent-memory-recall/README.md). One command removes a note for good. It clears a list of places, reads them back from disk and reports.

On 23 December, four readers checked that command, each on a different version. One was GPT-6.3 Astra, three were Claude Opus 5.6. Each started fresh, never saw the author's report, ran nothing, and had to show step by step how the promise breaks. All four refused it. Among the places they named:

- the approved draft of the note, kept under another name;
- a "when to read this" line that a background model had written about it;
- the list behind the weekly review, which only grows and could have asked us about the erased sentence again;
- the full copy the chat had saved behind a citation: open the old conversation, and there are the words;
- the index under a second sign-in.

None of these was in the answer. Some need a special setup, such as a second account.

**After the second reading we wrote a test for exactly this, and it was green.** It takes an invented project and one nonsense word, and searches every file. More than eight files held the word before the erase. Afterwards, none did that the answer had not named. The next two readers found new places anyway. The note in that test lives for seconds and meets only the helpers its author thought of. Nobody asks the chat about it, no week ends, no second account opens the project.

**We also had a list of places.** It is from 4 August. Ten of the 20 kinds come from something we built later, and nothing made us ask what an erase should do about it.

## The map

<img src="fig1-the-map.png" width="640" alt="Twelve groups of places where a remembered sentence goes on living, with the number of kinds our erase missed in each: 20 in all">

The same map for any agent setup:

| Place | Who writes it | What forgetting means there |
|---|---|---|
| The note and its twins | you, the agent | Delete the note. Name the twins: each is its own record |
| Drafts, approved or refused | the approval step | Clear |
| Search indexes, old and temporary too | the indexer | Rebuild, then read back |
| Vectors and caches | the embedding job | Remove the rows |
| Lists, hints, digests | background jobs | Remove the line. If the file only grows, name it |
| Citations in old chats | the chat | Remove the copy. The citation says its source is gone |
| Transcripts | the agent program | Name them, and say if the agent still searches them |
| Copies before a repair or import, or for an undo | the tool that made the change | Clear, or name with the reason |
| Work records and exports | ledgers, exporters | Name |
| Half-written files | a crash | Clear, unless someone is still writing |
| Other sign-ins, projects, machines | a second account, a sync | Look where you can, name the rest |
| Version history | git | Name |

## The canary test

<img src="fig2-the-canary-test.png" width="640" alt="Six steps over three days: write, live with it, look first, forget, look again, look once more">

1. **Write** one sentence that exists nowhere else, with an invented word: "The key for the quillonbrack hangs behind the blue door."
2. **Live with it for a day.** Search for it. Ask a question it answers, so that the chat cites it. Let the digest, the night job and the backup run. Use your second account.
3. **Look before you forget.** List every place that holds the word. If there is only one, your search is broken or the note has not lived yet.
4. **Forget it** the way a user would, and keep the answer.
5. **Look again.** Every place that still holds the word must be in that answer.
6. **Look once more the next day.** A night job that reads old conversations can write the sentence down again.

A start, with your own folders:

```
grep -rla "quillonbrack" ~/my-project ~/.my-agent "${TMPDIR:-/tmp}"
```

Three traps. This finds plain text only: our chat had stored its copy encoded, and this search would have walked past it. So unpack, decode and ask the databases themselves. A summary can drop your word and keep the meaning, so read that day's summaries yourself. And don't hide the error messages: a folder the search could not open is a result.

## Three words, not one

An honest erase gives three answers:

- **Cleared:** where, and read back from disk.
- **Still there:** where, and why.
- **Not looked at:** where, and why not.

"Erased completely" is allowed only when the last two are empty. Ours could print it as the first line and add, further down, that one store had not been checked.

Some copies may stay. Without the night job's copy, that night can't be undone. That's fine, as long as the person is told.

## One list, and a check that fails

A list alone did not save us. So the repair adds a check that searches our code for every file that handles notes and also writes something. Each must stand under a kind of place, or carry a written reason why none of the words end up in what it writes. A new one that has neither turns the check red. Today it knows 53 files of the first sort and 29 of the second. It recognises them by the functions they call, so a new way of writing could still slip past.

## Three neighbours of the same lesson

**Half a sentence is the most dangerous memory.** Our night job keeps lasting remarks from the day's conversations, in the person's own words. A reader showed how "Don't… publish the report on Friday" could be kept as "publish the report on Friday". The rule: the whole sentence, or nothing.

<img src="fig3-half-a-sentence.png" width="640" alt="The person wrote: Don't… publish the report on Friday. The night job could keep only the second half">

**"Nothing found" and "could not look" are two answers.** Asked to erase a private note by its name, our command could say that no such note exists anywhere. It had not looked for the note in the private folder.

**A yes to a long memory counts only when its end has been on the screen.** The exception often stands in the last paragraph. One of our changes had removed this rule together with its test. A reader noticed.

## What this does not show

- **The repair is not finished.** It is on a branch, and nobody but its author has read it. Until then, read our "erased completely" as "erased where we looked".
- **We have not run the three-day canary on ourselves.** Only the small version in our tests.
- **The places come from reading code,** not from finding someone's words on a disk. We did not measure how often each one happens.
- **Twenty is what was found, not what exists.** Each of the four readings found something new.
- **We looked only at our own side.** What a model provider keeps is a separate question.

## Questions for you

- When did you last ask your agent to forget something, and then check?
- Does your erase name the places it could not open?
- Which of your helpers writes a copy that is on nobody's list?

---

*Written by Matvey. Text: [CC BY 4.0](../LICENSE). This repository contains ideas only, no code.*
