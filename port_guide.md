# Migrating agent memories and tasks to Tabula and Pensum

This guide is for the agent leading a migration from existing memory and task tools, or from a collection of plain files, to [Tabula](https://github.com/debuggin/tabula) for memories and [Pensum](https://github.com/debuggin/pensum) for tasks. If your agents also used a map of the code, it covers replacing that with [Forma](https://github.com/debuggin/forma).

By the end, every agent uses the new stores, nothing an agent reads still refers to the old ones, and the records are true, clearly worded and in the right place.

That last part takes most of the work. When we migrated our own stores, loading the data took minutes, while reviewing it took far longer and mattered far more. Even so, within a day of switching we had to change the priority of 359 tasks, split up our epics and move 780 items, and add 47 missing dependencies. We also found that not one of our 1,579 memories still said where it came from. Each of these gaps now has a step in this guide that prevents it, so you should end up where we are now, not where we were on the day we switched.

The migration has six phases: back up the old stores and convert them to one plain form, correct the records, review the result as a whole, load it into trial stores and verify it, switch over, and clean up. The old stores stay in service until the switchover, so nobody's work is interrupted before then.

[old_sources.md](old_sources.md), next to this file, explains how to get the data out of the tools you are most likely to come from, and out of any others.

## Prerequisites

You need Docker, Git, curl, OpenSSL, Python 3.11 or later, and a POSIX shell on Linux or WSL. Allow plenty of disk space: the Tabula image alone is 6 GB, and building it temporarily needs more.

Run every command in this guide from a single working directory outside any repository. It will hold private data, so restrict access to it, and never commit or upload anything from it. The exceptions are commands that read a project, such as `git log`, `bd` and `gh`: run them in the project's folder, and write what they export to your working directory.

Check that the directory really is private, and do the same later for every folder that holds a backup. On Linux and macOS, `ls -ld <folder>` should begin with `drwx------`. A drive formatted for Windows ignores such a mode and the `umask` below, and macOS can ignore the owners on an external drive. On Windows, that includes a folder which WSL shows under `/mnt`: a folder on a second drive usually takes over rights from the drive that let everybody with an account on the PC read it, and often change it. `icacls <folder>` in PowerShell shows them and changes nothing. If it lists `Users`, `Authenticated Users` or `Everyone`, in the language of your Windows, choose a folder inside your own user folder instead, which other people's accounts can't read.

On Windows, agents that don't run inside WSL keep their settings and conversations in your Windows user folder, which WSL shows as `/mnt/c/Users/<you>`. In that case, use that folder wherever this guide or [old_sources.md](old_sources.md) says `~`, and run the installers in Git Bash. If you have agents in both places, look in both.

```sh
umask 077
git clone https://github.com/debuggin/pensum.git
git clone https://github.com/debuggin/tabula.git
```

Read both README files and both `deploy/README.md` files before you continue. They explain how to build, run, back up and connect the two servers, and this guide relies on them rather than repeating them. Then build the images:

```sh
P=$(git -C pensum rev-parse origin/main); T=$(git -C tabula rev-parse origin/main)
PENSUM_REMOTE=$PWD/pensum sh pensum/deploy/build.sh "$P"
TABULA_REMOTE=$PWD/tabula sh tabula/deploy/build.sh "$T"
```

Later commands use these and other variables. Keep the assignments in a file that you can source in a new shell.

Now check that the names and ports this guide uses are free:

```sh
docker ps -a --format '{{.Names}} {{.Ports}}' | grep -E '^(tabula|pensum)'
docker volume ls -q | grep -E '^(tabula|pensum)-'
ss -ltn | grep -E ':(8769|8770|18769|18770) '
```

No output means that they are. If the user's own Tabula and Pensum are already running, follow [Add a project to stores that are already in use](#add-a-project-to-stores-that-are-already-in-use). If something else has taken a name or port, leave it alone and choose others: in the commands below, and in your clones, where the names and ports are written into `run_live.sh`, `run.sh`, `backup.sh`, `restore.sh`, `verify.sh`, `retention.sh` and `install.sh` in the two `deploy` folders.

Each build runs the project's tests first. If a build stops with `is there already` and exit code 1, the image for that commit already exists, its tests passed when it was built, and you can use it. Stay on these two commits until the switchover is complete. If you have to move to a newer one, repeat the trial.

## Before you start

**Back up the old stores.** Export everything the old tools can give you, including finished tasks, deleted notes, comments and timestamps, and copy their raw data files as well. Keep the backup in a [private](#prerequisites) directory that agents don't search, record checksums, and then prove that it is usable: open the copies, count the records, and compare the counts with what the old tools report. Keep this backup after the migration too. It will be the only place where finished tasks and old IDs can still be looked up.

```sh
(cd <backup directory> && sha256sum <files> > sums.txt && sha256sum -c sums.txt)
```

**Convert the old stores to one plain form.** Write every record of every old tool, whatever its state, to a single file, `old.jsonl`. [old_sources.md](old_sources.md) describes the format and how to fill it. From here on, this guide works with that file, so it doesn't matter which tools the records came from.

**Collect what the user actually said.** You will check most records against the user's own words, which survive in past conversations. Claude Code stores these in `~/.claude/projects/<project>/<conversation>.jsonl`, and Codex under `~/.codex/sessions`; for other agents, look in their settings folder. Extract every message the user wrote into one file, with an ID, a UTC timestamp, the project, the text, and the message it replies to; a bare "yes" means nothing without the question. Exclude text that was injected by a tool and conversations that were started by another agent. Include messages the user sent while an agent was busy and options they picked from a list, since these are stored in a different format and are easy to miss. If the conversations no longer exist, note which records rest only on an agent's word, so that you can tell the user before the switchover.

**Find out who works here.** List every agent app on the machine, every account it is used with, and which of them the user talks to directly. That determines how each is connected later:

| | Claude Code | Codex | Antigravity | Any other MCP client |
|---|---|---|---|---|
| Set up by | the installers, for `~/.claude` and every `~/.claude-<name>` | the installers | the installers | you: add each server's URL and the header `Authorization: Bearer <token>` |
| Project of a folder is set in | `.mcp.json` in that folder | `.codex/config.toml` in that folder, once Codex trusts the project | nowhere, so Pensum's `next` and `find` and Tabula's `remember` name it in each call | a `Project` header if the client can set one per folder; otherwise as for Antigravity |
| How the servers know who is calling | a hook that the installers add | from the call itself | from the call itself | Pensum needs the headers `Pensum-Runner`, `Pensum-Model` and `Pensum-Conversation`; Tabula treats the client as a main agent |

Only a main agent, the one a person talks to, may change memories; an agent that was started by another can only look them up. Tabula enforces this for the first three. An unknown client can't be told apart, so if it mustn't change memories, give it Tabula's read-only token. If a single agent does all the work here, it is the main agent and nothing else changes.

During the migration, agents assisting you should write only to files, and a single program under your control loads the data. Both servers accept calls from such a program.

**Plan the downtime.** Correcting records doesn't interrupt anyone, but the switchover does. No agent may be working at that point, because anything written to the old stores after your final export would be lost.

**Know how to roll back.** Until agents start writing to the new stores, rolling back is simple: stop the new servers, start the old ones, and restore the agents' configuration files. For that reason the switchover only stops the old stores and never deletes them.

## Settle the projects first

Old stores often hold several projects under one roof, sorted by whichever folder an agent happened to be in. Untangle them before you correct anything, because the project decides what a record is checked against and who will see it.

1. List the user's projects from their repositories and messages, not from the labels in the old store. A repository is usually one project, and so is a set of repositories that always change together.
2. Give each project one short, lowercase name. Use exactly the same name in Tabula, in Pensum and in the agents' settings. Nothing translates between them, so a project that is `harbour` in one place and `harbour-app` in another is two projects.
3. Assign every record in `old.jsonl` to a project by reading what it is about. A label such as "common" means nothing until you have checked it.
4. Decide what is `global`. A global memory applies to every project the user has, including ones that have nothing to do with each other: how to commit, how to write reports, what never to do without asking. A fact about two of five projects isn't global; store it in the project that owns the subject. A task always belongs to exactly one project.
5. If a project deviates from a global rule, keep both: the global memory states the rule, the project's memory states the exception, and a link connects them. Tabula then shows the exception beneath the rule.

Write down which folder belongs to which project; the agents' settings will need it.

## Working files

You will do all your editing in five JSON files and treat the old stores and `old.jsonl` as read-only. `memories.json`, `tasks.json`, `cuts.json` and `left.json` each contain an array of records like those shown below; `projects.json` contains a single object.

`memories.json` contains one record for each memory to be created in Tabula:

```json
{"name": "ticket-changed-once", "place": "harbour",
 "text": "A ferry ticket can be changed once, up to an hour before the boat leaves (the user, 2024-05-02: \"once is enough\").",
 "source": "the user, 2024-05-02, about the ticket page", "evidence": "m118", "made": "2024-05-02T08:11:00+00:00",
 "replaces": ["n-17", "n-52"], "links": ["tickets-by-phone"]}
```

- `name` identifies the record within these files only. It is never loaded into a store.
- `place` is a project name, or `global` for a memory that applies to every project.
- `source` is required. It says where the statement comes from, in words that still mean something later: who said it and when, a file and commit, or a measurement. Describe an old record by its kind and date ("an agent's note of 2024-05-09, origin unknown"), not by its ID or tool. We lost all of ours because our loading program didn't pass the field on, and without it nobody can tell what to check a memory against.
- `evidence` holds the ID of the message or old record for whoever checks your work. It is never loaded.
- `made` is the creation time of the old record, or of the most recent one if several were merged. For a record with no predecessor, use the time of its source, such as the message or commit. An item cut from a comment takes the comment's date. For something you established yourself, including a new epic, use the time at which you did so. If only the day is known, use midnight UTC. If the old record has no date at all, use that of the message or commit it rests on, or else the date of the export, and say in `source` that the date is not the original one.
- `replaces` lists the IDs of the old records it was made from, and `links` names related memories. Name each pair in one of the two; the other then counts as linked, too.

`tasks.json` contains one record for each item to be created in Pensum:

```json
{"name": "change-page", "kind": "task", "title": "A passenger can change a ticket on the web page", "priority": 2,
 "place": "selling-tickets", "fields": {"description": "...", "acceptance": "..."},
 "memories": ["ticket-changed-once"], "waits_for": ["payment-research"], "made": "2024-05-03T10:00:00+00:00",
 "replaces": ["T-9"], "comments": [{"at": "2024-06-01T09:00:00+00:00", "by": "agent-4", "text": "..."}]}
```

Here, `place` is the name of the epic that contains the item or, for a top-level epic, the name of the project. An epic has no `priority`, and its `purpose` stands in `fields`. `waits_for` names the items that must be finished first. New IDs don't exist until the data is loaded, so when a text refers to another item, write a placeholder such as `{{change-page}}`. In a comment, `by` is simply a name, `migration` for your own; the loading program turns it into the headers Pensum needs.

`projects.json` lists the memories that apply to all work in a project, for example `{"harbour": ["plain-words"]}`. Every project has an entry, if only with an empty list, because you will create them all from this file.

`left.json` accounts for every old record that isn't migrated: `{"old": "n-31", "why": "progress note, long out of date", "source": "the note itself"}`.

`cuts.json` contains one record for each old task that you migrate, including those you leave whole. It lists every result the old task asks for and the item that each one went to:

```json
{"old": "T-12", "asks_for": {"The crew can scan a ticket at the gate": "scan-at-the-gate",
                             "The office sees what was sold each day": "daily-sales",
                             "The kiosk sells tickets too": "left: the user gave up the kiosk on 2024-05-20 (m140)"},
 "why": "two results that are left, each of use without the other"}
```

- The keys of `asks_for` are results, not steps; [Cut the work anew](#cut-the-work-anew) explains the difference. A task that already was one piece of work has one. A task that was only a step names the result it belongs to.
- A result that needs no item, because it is done already or no longer wanted, says `left:` and the reason. If that goes for the whole task, it belongs in `left.json` instead and has no record here.
- A parent that did nothing but hold its subtasks together names only the epic it became. Each subtask has a record of its own.
- `why` says why you cut the task there, or left it whole.

Together, these files must account for everything: **every ID in `old.jsonl` appears exactly once, either in a `replaces` list or in `left.json`.** The only exception is a record you split, whose ID appears in the `replaces` list of each part, including one that was cut from a comment, and in that of the epic if it became one. A note that turns out to be a detail of a task goes into the `replaces` list of that task. When a task also taught a lesson that becomes a memory, its ID stays with the task or, if the task is finished, in `left.json`; the memory's `replaces` is empty, and its `source` says that it comes from a comment on a task.

Write a small validation program and run it after every round of edits. It should enforce this rule, list the split records so that you can confirm each one, and report:

- duplicate names;
- links, memories, places, `waits_for` entries and `{{...}}` placeholders that refer to a name that doesn't exist, and items that wait for each other in a circle;
- differences between `cuts.json` and the `replaces` lists in `tasks.json`, in either direction. An epic that a task with several results became is no difference;
- for you to read, not as errors: every old task that had subtasks, phases or a list in its text and became a single item, with its `why`;
- memories of more than 120 words, memories with identical text, and memories without a source;
- memories without any link, epics that have a priority, and other items that don't;
- old IDs or names of the old tools in any text, source, title or comment that will be loaded (if a tool's name is an everyday word, look at each case);
- quotations that don't appear in the user's messages (a corrected typo or the label of a button is fine, but look at each case);
- required fields that are missing, and timestamps that don't match the format shown above;
- anything that looks like a password, key or token. Have the program read known secrets from the export at run time; hard-coding them would create another copy.

## Correcting memories

A memory tells an agent how to do things here, long after the work that taught it is finished. A good one is a single rule or fact that somebody who has read nothing else understands, that says whose word it is, and that would change what an agent does.

Review every memory, and check every statement in it against its source. Sampling isn't enough: about one in four of ours turned out to be wrong.

**Is it accurate?** Find the message behind each statement attributed to the user. Check the wording, the date and the meaning, and read the question it answered. Dates are often off by a day when a time near midnight was recorded in local time, so use UTC throughout. Watch for missing conditions in particular, because "no, unless..." tends to get recorded as "no". Check statements about code or infrastructure against the current code or system.

**Who said it?** Agents tend to record their own conclusions as if they were the user's decisions, and after a while the two are impossible to tell apart. Quote the user briefly, with the date, and label everything an agent added: "the agent's interpretation: ...". Then the user can correct a wrong interpretation instead of being told that they said it. If no message supports a statement, don't attribute it to the user. When the user merely approved a proposal, say exactly that: "the user agreed on 2024-05-02 to ...". Descriptions of how things work that only an agent ever wrote down are worth keeping if someone's work depends on them, as long as the memory states their origin or says that it is unknown.

**Is it still true?** Search later messages for the same subject, using several different phrasings. The user's most recent decision wins: write the memory to reflect it, and list the superseded records in its `replaces`. Preserve any part of the older decision that still applies. State only what holds now; Tabula keeps the history. If the user wants something that the code doesn't do yet, write it as wanted, not as if it were there. If you can't tell which statement is more recent, or whether both concern the same thing, ask the user.

**Will it still hold after this work is finished?** Two kinds of notes look like memories but aren't:

- *Something that holds only for now:* who is working on what, what is paused, an instruction for the job at hand. Every other agent that finds it will take it as meant for itself. Leave it out, or put it on the task it concerns if that is still open. An order the user has set for the work as a whole ("first the ticket sales, the timetable after the summer") is different: it guides everyone, so it is a memory, and says how long it holds.
- *A detail of one task:* its state, what was tried, a design decision, the findings from one commit. It belongs in that task's description. If it also taught something lasting, the lesson becomes a memory and the details stay with the task.

Tasks refer to memories, never the other way round, because tasks end and memories stay.

**Does it cover a single topic?** A memory holds one rule or fact in about 120 words at most. Split anything broader into separate memories and link them. When you do, restate the subject in every part. We learned this the hard way: after we split our long memories, search results got worse, because sentences such as "It must never wait" no longer said what "it" was. Open each memory by naming its subject in plain words, and state when it applies. If the old text referred to another record by ID, spell out what it meant and add a link. Don't press memories into a template, though, because texts that all look alike are hard to tell apart in a search.

**What belongs with it?** Link memories that somebody reading one would want to see too: parts of a split memory, a rule and its exception, a decision and its reason. Do this for every memory while you have its subject in mind. It is easily forgotten, and Tabula doesn't do it for you. A memory with no link at all should be one you have looked at and found to stand alone.

**Where does it apply?** Check the project of every record once more, now that you know what it says. If the user's messages don't settle the question, a rule about how agents behave is `global`, and anything about the product or its code belongs to the project. Add the question to your list for the user.

**Is it a duplicate?** Merge memories that say the same thing into one that keeps the conditions of both, and list all the old IDs in its `replaces`.

**Should it be migrated at all?** Besides what holds only for now, leave out the following, and record the reason in `left.json`:

- progress notes, such as "finished X today, Y is next";
- instructions for using the old tools;
- what the code itself says at a glance;
- passwords, keys and tokens. Tell the user where you found one, without repeating it, and recommend changing it;
- anything else that wouldn't change what an agent does.

**Is anything missing?** Finally, read all the user's messages from beginning to end and ask of each one whether it expresses a lasting rule or preference that no memory records yet. A rejected idea counts too, or some agent will propose it again. Check finished tasks as well, since lessons are often mentioned only in a closing comment. A memory with no predecessor has an empty `replaces` list.

## Correcting tasks

A task tells an agent what to do. A good one is a single piece of work with a single result. An agent that has only the task and its memories knows what is wanted and why, can start without asking, can take the work from beginning to end, and can tell when it is done.

Finish the memories first, because tasks refer to them. Then check each task against the code, the user's messages and the corrected memories. Expect the new list to have a different number of items from the old one: what you carry over is the work, not the records.

### Decide what is still open

Finished and cancelled tasks go in `left.json`; the backup preserves them. Then examine the open tasks, many of which will turn out not to be open at all:

- **Already done:** the code or a test you have run demonstrates every acceptance criterion. Record the task in `left.json` with the commit. If only some of the criteria are met, keep the task and reduce it to what remains.
- **Superseded:** the user has since decided otherwise. Record it in `left.json` and cite the message. If the decision only changed the task, update the task.
- **Duplicate:** merge the tasks into one, and list all the old IDs in its `replaces`.
- **A notebook:** an item that serves as a running log or a handover note. Move what is still to be done into tasks, and leave the rest out.

Be careful before you declare a task done. If you are wrong, the work disappears, and nobody notices until it is needed.

### Cut the work anew

Many old tasks were never a single piece of work. Some are headings for a whole area, some are only a step of another job, and some hold whatever came up in one conversation. Better wording doesn't cure that. Ask what results the old task was meant to bring about, and make the items from the answer.

Do this now, not after the load: in Pensum a task can't become an epic, because an epic has no work of its own. In one migration with an earlier version of this guide, seven umbrella tasks were loaded as tasks, and each had to be rebuilt by hand as an epic afterwards, with 21 tasks among them.

**Is it one piece of work?** Three questions tell you:

- *Does it have one result?* You can say in one sentence what will be true at the end, and that sentence is its title. If it takes an "and", ask whether one half would be worth having without the other. If so, there are two results.
- *Can one agent do it, and somebody else judge it as a whole?* The more a piece of work covers, the more can go wrong in it without being seen.
- *Can it be shown to be done by itself?* When it is finished, everything works, even if nobody ever starts on the next piece. It waits only for what it can't be started or shown without.

The number of parts, words or hours doesn't answer these questions: a long task with one result stays whole, and a single line that asks for two is cut.

| The old task | What it holds | What it becomes |
|---|---|---|
| "Online tickets. Buying on the web page, receipt by mail, crew scans at the gate, daily sales for the office." | Four results, each of use without the rest | An epic, "Passengers travel on tickets bought online", with four tasks: "A passenger can buy a ticket on the web page", "The buyer gets a receipt by mail", "The crew can scan a ticket at the gate" and "The office sees what was sold each day" |
| "Timetable to the new database. Phase 1: create the tables. Phase 2: copy the data. Phase 3: switch the page over. Phase 4: delete the old file." | One result in four steps. Tables that no page reads are of no use to anybody | One task, "The timetable page reads from the new database", with the steps in its description |
| "Ticket page: children pay the full price, do we still give the group discount? Also a dark mode." | A fault, a question and a wish that only share a page | A bug, "A child is charged the full price"; a research item, "Do we still give the group discount?"; and a task, "The ticket page has a dark mode" |
| Three tasks: "Add dog tickets to the price list", "Show dog tickets on the page", "Test dog tickets" | Parts of one result, of no use separately | One task, "A passenger can buy a ticket for a dog", with all three IDs in its `replaces` |

The word "phase" settles nothing. If each phase leaves behind something that people can already use, such as one harbour after another moving to the new timetable, the phases are results, and you cut there. The same goes for subtasks. Read them together with their parent as one text: those that are results become items, with the parent as their epic, and those that are steps go into the text of the item they serve. If the parent of results also had work of its own, that is one more item.

An umbrella task becomes an epic only if its pieces share a goal and no epic states that goal yet. Otherwise, put each piece in the epic that its subject belongs to.

**Don't cut a job into its steps.** That mistake is as easy to make as the other. In a test without this section, an agent turned new number plates for a workshop's bicycles into four tasks: choose the size, make the print file, test the foil, and print and fit them all. Only the last one gives anybody a plate. A title that says what somebody does ("Run the import") instead of what is true afterwards often gives a step away. Leave good tasks as they are, small ones included.

**Lose nothing.** Go through the old text sentence by sentence, with its comments and subtasks, and enter every result it asks for in `cuts.json`. Comments often hide one that has nothing to do with the rest of the task. Then hand on what belonged to the whole:

- A reason, limit or decision is repeated in each piece that needs it, because whoever opens the piece won't see the old text.
- Comments, memories and dependencies go only to the pieces they concern. What waited for the old task now waits for the piece it needs.
- If the old task asked for proof that everything works together, that proof is a piece of its own, and waits for the others.

Finally, read only the pieces. Would somebody who had finished them all have done everything that was asked for, and nothing that wasn't?

### Choose the kind and fill in its fields

A `task` makes or changes something. A `bug` is something that doesn't work. `research` produces an answer, so tasks that ask someone to investigate, decide or find out are research, whatever the old store called them. An `epic` groups other items and has no work of its own. Only epics can contain other items.

Pensum rejects a new item without these fields:

| Kind | Required when the item is created |
|---|---|
| `task` | `description`: what to do and why, including any decisions already made about how to do it. `acceptance`: how to tell that it is done, and how to demonstrate that. You may choose how to demonstrate it, but not what the user wants |
| `bug` | `symptom`: what was observed, and what must be true once it is fixed. The optional `defect` field is for a proven cause only; describe a suspected cause in `symptom`, as a suspicion. A bug has no `acceptance`, so when an old task becomes a bug, put its criteria here |
| `research` | `question`: what to find out, and what will be decided on the basis of the answer |
| `epic` | `purpose`: what it is for. An epic also needs at least one memory, either its own or one inherited from its parent epic or project |

**Write for a stranger.** Say what exists today, what should exist instead, and what is already settled, with the file or command where that helps. Put the facts into the text itself; a report on somebody's disk may be gone by the time the task is picked up. An acceptance criterion describes something that can be observed ("a ticket changed on the phone shows the new time"), not a sentiment ("works well") and not a sentence that would fit any task.

**Never invent content to satisfy a required field.** We once required a design for every task and duly received one for every task. Many merely restated the description, and almost as many settled questions that nobody had actually decided. If a task has no acceptance criteria, look for them in the user's messages; "it has to open on my phone, too" is one. If there is nothing to find, consider how much is unknown:

- If the whole task depends on the answer, for instance because nobody has said what is wanted, or because the idea came from an agent and the user never asked for it, migrate only the open question, as research. The task itself can be created once the question is answered.
- In every other case, migrate the task and state in its description what is not known and that the user has to be asked. That includes code you can't find.

In both cases, add the question to your list for the user. An open question holds up other items only if their work can't begin without the answer. Don't turn an unknown that several items share into a research item they all wait for: in a test of this guide, one such item blocked eight of fourteen tasks.

Pensum has no design field, so move any design decisions that were really made into the description and discard the rest.

**Write a title that describes the result.** The title of a task says what will be true when it is finished, and the title of a bug says what was observed. Leave out phase numbers and IDs, and replace titles such as "Fix stuff".

**Fold comments into the text.** If a comment established something, add it to the description. Migrate a comment only if it tells the next agent something useful that doesn't belong in the description. All items are created as open, so if someone was working on one, note that in a comment of your own, with the current time in `at`.

### Divide the work into epics by meaning

Old stores tend to group tasks by phase, sprint, batch or a round number per group. Such epics say nothing about what is in them, and an agent looking for related work won't find it. Build the epics anew from what the tasks are about, and make as many as that takes:

- An epic states a goal, as its title and its purpose: "Passengers pay in one step". Its child epics are the kinds of work that really occur in it, each with an outcome of its own. "The tests run on the new framework" might contain "The payment tests run on the new framework" and "The timetable tests run on the new framework".
- Split an epic when it contains kinds of work that somebody would pick up separately, never because it has reached a certain size. Thirty tasks of the same kind may stay together, and an epic with two is fine if they serve a purpose of their own.
- An item belongs where its subject is, not where it was found. A payment bug that turned up while somebody tested the timetable belongs with payments.
- Don't migrate an epic that is merely a phase or a number, or one that is empty. Record it in `left.json` and give its tasks a place by what they are about.

A small project needs very little of this. With a handful of tasks, one epic that states what the project is for right now is enough.

An epic passes its memories on to everything inside it. So when you move an item, check whether it still inherits the rules it needs, and attach those it would lose.

### Rate each item by how much its absence hurts

| Priority | Meaning |
|---|---|
| 0 | Something that used to work is broken, or someone is blocked |
| 1 | The stage being worked on now can't be reached without it |
| 2 | Its absence is felt every day |
| 3 | Things would be better, faster or cleaner with it |
| 4 | Its absence hardly matters |

Priorities exist to decide what comes next, so they only mean something if they differ. In our old store, nine out of ten tasks had the same one. Use the whole range, and rate each item afresh instead of adjusting the old number. A project with three items uses only the levels those three deserve.

- **1 is for the present stage only.** Work that a later stage can't do without is still 2 or lower until that stage begins, or it competes with what matters today. Find out from the user's messages what the present stage is. If a project has none, 1 is for whatever the user is waiting for.
- **Rate the item by itself, not for what waits for it.** Pensum works that out: an item becomes as urgent as the most urgent item that depends on it.
- **Don't rate epics.** An epic is as urgent as the most urgent unfinished item in it. Pensum derives this and rejects an epic that is given a priority.
- "Broken" alone doesn't make a 0. A footer that still shows last year was right once, too, but it hurts nobody, so it is a 4.
- A serious fault that was never right, such as one that loses money or data, is a 0 as well, because someone is suffering from it now.

### Record what really has to come first

One item depends on another only if it can't start, or can't be proven, until the other is finished. The links determine what an agent is offered next, so both kinds of mistake cost something: a false dependency blocks work without anyone noticing, and a missing one sends an agent into work it can't finish.

**Remove the false ones.** If two agents could work on both today, remove the dependency. Also remove dependencies on finished tasks, and don't chain the phases of a project so that each waits for the previous one.

**Look for the missing ones.** We warned our reviewers only about false dependencies and had to add 47 afterwards. For each item, ask what has to exist before somebody can begin. The answer is often in the text already ("uses the list from the morning page") without a link. Look closely at items that conclude something: a final test, a proof, a release or a rule that is supposed to hold everywhere depends on everything it covers.

Put a dependency on an epic only if all of that epic is really needed first.

### Attach the relevant memories

Give each item the few memories that bear on it most directly. Those are what an agent sees when it opens the item; of the ones inherited from epics and the project, Pensum shows only how many there are and where they come from. Links between memories lead from the nearest to the rest. Leave general rules to the epic, and put those that apply to all work in a project in `projects.json`.

## Dividing the review among several agents

One agent can review up to about a hundred records alone. Beyond that, divide the work if you can start other agents; otherwise work through the batches yourself, one after another. Whatever the size, have the result checked by an agent that didn't make the edits, or at least in a fresh session that has only the files.

Split the records into batches of 60 to 100, one file per reviewer. Keep each batch within one project, and keep records about the same subject in the same batch. Otherwise two reviewers may each keep a copy of the same rule, or each may drop theirs on the assumption that the other will keep it. A task and its subtasks always go into the same batch. Give each reviewer the batch, the user's messages, access to the code, the relevant sections of this guide and, for tasks, the finished memories and the list of epics. Reviewers of tasks cut them anew, keep `cuts.json` for their batch, and may add the epics this calls for. Reviewers must record a decision for every record, including those that need no change, and save their work often. They must not edit anyone else's batch; anything that affects another batch goes into a notes file. Use a capable model, because this work depends on judgement.

Then have the second agent check every record against its source, starting with the ones that were left out. For tasks, the checker reads the old text beside the new items: is each of them one piece of work, was a job cut into its steps, and is anything missing that the old task asked for? The checker should correct mistakes, not style, and cite the message or line of code that proves each one. In our tasks, the second reading found a fault in more than one record out of five. After a correction, repeat only what it could have affected: have the changed records checked again, and run the validation, and later the comparison, on everything. Stop when a check finds nothing that would mislead somebody.

Merge the batches yourself:

1. Work through the reviewers' notes.
2. Wherever a record was dropped because another one covers it, confirm that the other one is still there.
3. Look for duplicates across batches. Tabula will help during the trial, because it reports similar memories as they are saved.
4. Read all the memories on each subject together, once. Contradictory rules are often worded so differently that no similarity search pairs them up.

## Reviewing the whole

Reviewers see their own batch, and some mistakes are only visible from above. Ours each rated their tasks sensibly, but when somebody finally looked at them side by side, more than a quarter turned out to be rated too high. They had also been told not to create epics, so the old phases came along. So before you load anything, let **one** reader go through everything at once, project by project, with the authority to change it. It can be you. Use a listing with one line per item, grouped by epic, that shows the priority, the title and what it waits for.

1. **Pieces.** Is every task cut well? Read `cuts.json` next to the listing. Look hardest at titles that name an area ("Payments") or a step instead of a result, or contain an "and", and at the old tasks your validation program printed for you. Cut what still holds several results, and rejoin what can't be shown to be done alone. Bring `cuts.json` up to date, `why` included: it is your list of every task that was looked at. Don't load anything while it still shows an umbrella task that became a task.
2. **Epics.** Read the titles of each epic's items in one go. Can you say in one sentence what they have in common, and is that the epic's title? Where you find several kinds of work, make new epics. Where an item is about something else, move it.
3. **Priorities.** Sort the items by priority and compare neighbours. Would the user really want every 1 before every 2? Is everything rated 1 part of the present stage? If most items share one number, rate them again.
4. **Dependencies.** Follow the chain backwards from each of the project's goals. Is there anything on the way that no link connects, or that no item covers? Such a gap is a question for the user; make an item of it only if the user's own words ask for it. Then look at the items that nothing waits for and that wait for nothing, and confirm that they really stand alone.
5. **Memories.** Read the global ones in a row and ask of each whether it holds in the user's most unrelated project. Then go through those without a link.
6. **Questions.** Collect the open questions, remove any that the messages already answer, and put the rest to the user all at once, in plain language. If nobody answers, proceed as the records say and keep the questions for the switchover.

Run the validation program again afterwards.

## Loading the trial stores

Load the data through the servers' own MCP tools, so that every record passes the same checks as one written by an agent. Loading through the tools takes a few seconds per memory, and less per task, so run the load in the background, where no time limit can cut it off. If it is interrupted all the same, start again with new, empty volumes.

Start two temporary servers alongside anything that is already running. `TV` and `PV` name their Docker volumes. Choose new names for each trial, but keep the `-try-` in them, because the commands that clear a trial away delete only volumes with that in their name:

```sh
TV=tabula-try-1 PV=pensum-try-1
```

The next block starts the servers on whatever volumes `TV` and `PV` name, and creates those that don't exist. You will use it again, unchanged, for every later trial and for the final load.

```sh
TABULA=tabula:$(echo "$T" | cut -c1-12) PENSUM=pensum:$(echo "$P" | cut -c1-12)
mkdir -p tokens
for t in full read; do [ -s tokens/$t.txt ] || openssl rand -hex 32 > tokens/$t.txt; done
docker run -d --name tabula-fill -p 127.0.0.1:18769:8767 -v "$TV":/data \
  -e TABULA_AUTH_TOKEN="$(cat tokens/full.txt)" -e TABULA_READ_ONLY_TOKEN="$(cat tokens/read.txt)" "$TABULA"
docker run -d --name pensum-fill -p 127.0.0.1:18770:8770 -v "$PV":/data \
  -e PENSUM_TOKEN="$(cat tokens/full.txt)" -e PENSUM_READ_ONLY_TOKEN="$(cat tokens/read.txt)" "$PENSUM"
answers() { [ "$(curl -s -m 5 -o /dev/null -w '%{http_code}' "http://127.0.0.1:$1")" = "$2" ]; }
for n in $(seq 60); do answers 18769/health 200 && answers 18770/mcp 401 && break; sleep 1; done
answers 18769/health 200 && answers 18770/mcp 401 &&
  docker inspect -f '{{.Name}} is up on {{range .Mounts}}{{.Name}}{{end}}' tabula-fill pensum-fill
```

The last command must print a line for each server, with the volume you chose. If it names another volume, the containers of an earlier trial are still running and the new ones weren't started: run `docker rm -f tabula-fill pensum-fill`, which leaves the volumes alone, and then the block again. If it prints nothing, check `docker logs tabula-fill` and `docker logs pensum-fill`. Repeat the last four lines whenever you restart the servers, and put a time limit on every wait in your own scripts as well.

The Tabula endpoint is `http://127.0.0.1:18769/mcp` and the Pensum endpoint is `http://127.0.0.1:18770/mcp`. Each tool call is a single HTTP request:

```python
import json, urllib.request

def call(url, token, tool, arguments, headers={}):
    """Return the text of the response and whether the call was refused."""
    body = {"jsonrpc": "2.0", "id": 1, "method": "tools/call", "params": {"name": tool, "arguments": arguments}}
    headers = {"Authorization": f"Bearer {token}", "Content-Type": "application/json",
               "Accept": "application/json, text/event-stream"} | headers
    with urllib.request.urlopen(urllib.request.Request(url, json.dumps(body).encode(), headers), timeout=300) as answer:
        reply = json.load(answer)
    if "error" in reply:
        return reply["error"]["message"], True
    result = reply["result"]
    return result["content"][0]["text"], bool(result.get("isError"))
```

### Load the memories

Load memories before tasks, because tasks refer to them by their new IDs. Work from oldest to newest:

1. Call `remember` with `text`, `source`, and either `project` or `"global": true`. Always specify one of the two; otherwise Tabula may choose a project for you. If the call succeeds, the response starts with `saved t-xxxxx`, which is the new ID, even if it goes on to report a similar memory. Save the mapping from name to ID in `memory_ids.json` immediately.
2. Once all memories exist, call `link` with `id` and `to` once for each linked pair.

Log every response. If a call is refused, nothing was saved, and the response explains why, for example that the text is too long or covers more than one topic. If a response contains `saved a duplicate` or `Very near it`, Tabula has found a similar memory. Review each of these yourself, correct the files where necessary, and load everything again into new volumes. Keep a list of the pairs you have found to be different, because the next trial will report them again. Acceptance doesn't prove that a memory covers a single topic, because Tabula's check catches fewer than half of the memories that cover several.

### Load the tasks

Pensum records the author of every change, which you supply in HTTP headers. For your own calls, set `Pensum-Runner`, `Pensum-Model` and `Pensum-Conversation` to values that identify you. For a migrated comment, identify its original author: use only `Pensum-Person` for a person, or the three agent headers for an agent. If the old store recorded nothing but an agent's name, put it in `Pensum-Conversation` and set the other two to `not told`.

1. Call `add` with `kind` set to `project`, the project name as `title`, and the IDs of its `memories`. Create every project that a folder will be set to, even if it has no items yet, because `next` refuses a project that Pensum doesn't know.
2. Call `add` for each epic, parents before children, with `kind`, `title`, `belongs_to`, `memories` and `purpose`, but no `priority`. `belongs_to` takes the ID of the containing epic or, for a top-level epic, the name of the project. The response starts with `added p-xxxxx`. Save the mapping in `task_ids.json`.
3. Call `add` for all other items, from oldest to newest, with `kind`, `title`, `priority`, `belongs_to`, `memories` and the fields for that kind.
4. Once all items exist, call `change` to set `depends_on` where needed, and to replace the `{{...}}` placeholders with real IDs. Send the complete text of each field you change.
5. Call `comment` for each comment, using its author's headers and with real IDs in place of any placeholders. Load the comments of an item from oldest to newest, because Pensum always shows them in the order in which they were added.

When Pensum refuses an item, it lists everything that is missing. That usually means the record needs more work, so go back to [Correcting tasks](#correcting-tasks) rather than filling the gap with a guess. Pensum also shows the most similar existing item after each `add`. Review the ones it introduces with `have probably`, but expect false alarms in a small store, and keep a list of these pairs too.

### Restore the original dates

Every record now carries today's date, but agents need the original dates to weigh an old decision against a newer one. No tool can set them, so this one step edits the databases directly while the servers are stopped.

Have your loading program write three JSON files: `tabula_dates.json` with entries of the form `[new ID, made]`, `pensum_dates.json` in the same form, and `comment_dates.json` with `[new ID of the item, text, at]`, with the text exactly as you sent it and in the order in which you loaded the comments. Write all timestamps in the form `2024-05-02T08:11:00+00:00`, always with the `+00:00` offset. The script converts them to milliseconds for Pensum.

```sh
PYTHON=$(sed -n 's/^PYTHON=//p' pensum/deploy/python.sh)
docker stop tabula-fill pensum-fill
docker run -i --rm --network none -u 1000:1000 -v "$TV":/data "$PYTHON" python -c '
import json, sqlite3, sys
db = sqlite3.connect("/data/tabula.db")
with db:
    for id, made in json.load(sys.stdin):
        assert db.execute("UPDATE memories SET created_at = ? WHERE id = ?", (made, id)).rowcount == 1, id
print("memories:", db.execute("PRAGMA integrity_check").fetchone()[0])' < tabula_dates.json
python3 -c 'import json; print(json.dumps([json.load(open(f)) for f in ("pensum_dates.json", "comment_dates.json")]))' |
docker run -i --rm --network none -u 1000:1000 -v "$PV":/data "$PYTHON" python -c '
import json, sqlite3, sys
from datetime import datetime
ms = lambda at: round(datetime.fromisoformat(at).timestamp() * 1000)
items, comments = json.load(sys.stdin)
db = sqlite3.connect("/data/pensum.db")
number = lambda id: db.execute("SELECT number FROM items WHERE id = ?", (id,)).fetchone()[0]
with db:
    for id, made in items:
        assert db.execute("UPDATE history SET at = ? WHERE item = ? AND what = ?", (ms(made), number(id), "created")).rowcount == 1, id
    dated = set()
    for id, text, at in comments:
        same = db.execute("SELECT number FROM comments WHERE item = ? AND text = ? ORDER BY number", (number(id), text))
        comment = next((n for n, in same if n not in dated), None)
        assert comment, id
        db.execute("UPDATE comments SET at = ? WHERE number = ?", (ms(at), comment))
        dated.add(comment)
print("tasks:", db.execute("PRAGMA integrity_check").fetchone()[0])'
docker start tabula-fill pensum-fill
```

The output must include `memories: ok` and `tasks: ok`. Wait until both servers respond again before you continue. Links between memories and all later history entries keep today's date, which is correct because that is when they were created.

## Verifying the result

Copy each database to a local SQLite file. The servers can keep running while you do this.

```sh
for s in tabula pensum; do
  [ $s = tabula ] && V=$TV || V=$PV
  docker run -i --rm --network none -u 1000:1000 -v "$V":/data "$PYTHON" python -c '
import sqlite3, sys
store = sqlite3.connect("file:/data/%s.db?mode=ro" % sys.argv[1], uri=True)
copy = sqlite3.connect("/tmp/copy.db")
store.backup(copy)
copy.execute("PRAGMA journal_mode = DELETE")
copy.close()
sys.stdout.buffer.write(open("/tmp/copy.db", "rb").read())' $s > $s.db
done
```

There are four checks, and each finds what the others can't: nothing was lost, the stores have a healthy shape, the records are true, and an agent can work with them.

### Compare the stores with your files

Write a separate program that compares these copies with your working files. Don't reuse code from the loading program, or the comparison will share its bugs. These are the relevant tables:

| Store | Table | Contents |
|---|---|---|
| Tabula | `memories` | `n`, `id`, `project` (null for global memories, otherwise `n` in `projects`), `text`, `source`, `created_at`, `gone_at` (set when a memory is replaced or forgotten, so null for every record you loaded) |
| | `projects` | `n`, `name` |
| | `links` | `a` and `b`, each an `n` in `memories`. Each pair is stored once, and the table has no `rowid` |
| Pensum | `items` | `number`, `id`, `project` (a `number` in `projects`), `place` (the `number` of the containing epic, null for a top-level epic), `kind`, `title`, `state`, `priority` (null for an epic) |
| | `fields` | `item`, `field`, `text` |
| | `needs` | `item` depends on `needs` |
| | `memories` | `item` or `project`, and the memory ID in `memory` |
| | `comments` | `item`, `author` (a `number` in `authors`), `at`, `text` |
| | `authors` | `number`, `person`, `runner`, `model`, `conversation`. Values that don't apply are empty strings, not null |
| | `projects` | `number`, `name` |
| | `history` | the row whose `what` is `created` holds an item's creation date in `at` |

Compare in both directions, so that you find missing records as well as unexpected ones. Cover texts, places, sources, links, dates, titles, kinds, states, priorities, fields, dependencies, memories and comments. Also check that:

- every memory ID in Pensum exists in Tabula, because Pensum doesn't look them up there;
- every project in Pensum has the same name as its counterpart in Tabula, if it has one: a project without memories of its own doesn't exist there;
- no old IDs or names of old tools remain in either store;
- no `{{` remains, except in Pensum's `history` table, which keeps the original text of the fields you updated.

Then test the comparison itself. In a scratch copy of the databases, change a letter in a text and one in a source, delete a link and shift a date by a day, and confirm that the program reports all four. A comparison that has only ever reported success may not be checking anything.

### Take the measurements

Save this program as `measure.py` and run it with `python3 measure.py` in the directory that contains `tabula.db` and `pensum.db`. It only reads them.

```python
import collections, re, sqlite3, statistics
t, p = (sqlite3.connect(f"file:{f}?mode=ro", uri=True) for f in ("tabula.db", "pensum.db"))
share = lambda part, whole: f"{part} of {whole} ({100 * part / max(whole, 1):.0f}%)"

rows = t.execute("SELECT n, project, text, source FROM memories WHERE gone_at IS NULL").fetchall()
living, lengths = {r[0] for r in rows}, [len(r[2].split()) for r in rows]
linked = {n for a, b in t.execute("SELECT a, b FROM links") if {a, b} <= living for n in (a, b)}
print("MEMORIES", len(rows))
print("  length in words: median", round(statistics.median(lengths or [0])), "longest", max(lengths, default=0))
print("  global:", share(sum(r[1] is None for r in rows), len(rows)))
print("  with a source:", share(sum(bool(r[3]) for r in rows), len(rows)))
print("  naming the user, then a date:", share(sum(bool(re.search(r"the user.*\d{4}-\d\d-\d\d", r[2], re.S | re.I)) for r in rows), len(rows)))
print("  without any link:", share(len(living - linked), len(rows)))

for number, name in p.execute("SELECT number, name FROM projects ORDER BY name").fetchall():
    items = {r[0]: r for r in p.execute("SELECT number, place, kind, priority, id FROM items WHERE project = ? AND state IN ('open', 'claimed')", (number,))}
    work = {n for n, r in items.items() if r[2] != "epic"}
    epics = items.keys() - work
    if not work: continue
    above = lambda n: [n] + (above(items[n][1]) if items[n][1] in items else [])
    inside = collections.Counter(items[n][1] for n in work)
    needs = [(a, b) for a, b in p.execute("SELECT item, needs FROM needs") if a in items and b in items]
    own = collections.Counter(n for n, in p.execute("SELECT item FROM memories WHERE item IS NOT NULL"))
    everywhere = p.execute("SELECT count(*) FROM memories WHERE project = ?", (number,)).fetchone()[0]
    texts = collections.defaultdict(list)
    for n, field, text in p.execute("SELECT item, field, text FROM fields"):
        if n in items: texts[field].append(text)
    print("PROJECT", name, "-", len(work), "items to work on")
    print("  priorities:", dict(sorted(collections.Counter(items[n][3] for n in work).items())))
    print("  epics:", len(epics), "levels:", max((len(above(n)) for n in epics), default=0), "largest:", [(items[e][4], c) for e, c in inside.most_common(3)])
    print("  waiting for another item:", share(len({a for a, _ in needs} & work), len(work)), "| in any dependency:", share(len({n for pair in needs for n in pair} & work), len(work)))
    print("  with a memory of its own:", share(sum(own[n] > 0 for n in work), len(work)), "| with any, from its epics and project too:", share(sum(everywhere > 0 or any(own[m] for m in above(n)) for n in work), len(work)))
    for field, all_of in sorted(texts.items()):
        print(f"  {field}: {len(all_of)}, median length {round(statistics.median(map(len, all_of)))}, shortest {min(map(len, all_of))}, used more than once {sum(c - 1 for c in collections.Counter(all_of).values())}")
```

The numbers below are from our own stores, about 1,600 memories and 1,300 open items, taken the day we had finished putting them right. Where a number says something about quality, treat ours as the least you should reach. Where ours is poor, the last column asks for more.

| Measurement | Ours | What to look for |
|---|---|---|
| Length of a memory | median 76 words | A median near 120 words suggests that memories still cover several topics; a very low one, that conditions were cut |
| Global memories | 29% | There is no right share; it depends on how alike the projects are. Zero is right for a single project whose memories are all about its product; otherwise it means that nobody asked the question. If it is more than half, read them again |
| Memories with a source | 2%, a mistake we still have to repair | All of them |
| Memories that name the user and, after that, a date | 75% | Similar, if the user's messages survive, because a quotation is usually introduced that way. The others have to name an agent, the code or a measurement as their origin |
| Memories without any link | 3%, and rising, because nobody links the new ones | Only those you have looked at and found to stand alone |
| Priorities 0 to 4 | 6, 32, 204, 636 and 406 items | Very few 0s, few 1s, and no level with much more than half of the items |
| Epics | 127 on up to 5 levels; the largest holds 35 items | See below |
| Items with an unfinished dependency of their own | 30%; 49% are part of some dependency | Far fewer in a large project suggests that links are missing. If nearly all are waiting, phases have been chained |
| Items with a memory of their own | 85%; all of them if you count inherited ones | All of them, counting inherited ones. Look at each that has none of its own, because its reader sees only a number |
| Descriptions and symptoms | median about 700 characters, shortest 115 | Read the shortest ten. A description of one sentence is rarely enough for a stranger |
| Acceptance criteria | median 255 characters; 4 of 975 repeat another | Almost no repetition; a criterion that fits several tasks says when none of them is done |

**Small projects.** Percentages mean little below about thirty items, and the structure of a large project doesn't suit a small one. Our four smallest projects have four items each, in a single epic with no other epics inside it, and that is right for them. What doesn't change with size: every memory has a source, every item has a memory to go by and a criterion of its own, and the priorities differ unless the items really are equally urgent.

**A measurement is a reason to look, never a goal.** Every one of these numbers can be improved without making anything better: by linking memories at random, by adding a dependency that isn't real, by spreading the priorities evenly. When a number looks wrong, read the records behind it and correct what is wrong with them. If nothing is, leave the number alone.

### Read a sample

Now have somebody who didn't do the work, a fresh agent or the user, read 20 memories and 20 items picked at random by a program, or all of them if there are fewer. Give them the user's messages and the code. For each memory: is it true, does it name its subject and its origin, does it cover one topic, is it in the right project? For each item: is it still to be done, is it one piece of work, could you start now, would you know when it was finished, and do its place, priority and dependencies make sense?

For comparison: of 20 of our memories, all named their subject, 17 named their origin, and 2 covered more than one topic. All 12 of the items we read said how to tell that they were done, but 4 relied on a report outside the repository.

A fault in the sample is rarely alone. Work out what let it through, search all the records for the same thing, and correct every one.

### Use the stores as an agent would

The stores can match your files exactly and still be of little use in practice, so try them out with the read-only token in `tokens/read.txt`:

- **Ask Tabula.** Pick ten memories at random and have someone write a question for each, in everyday words that don't appear in the memory, the way an agent would ask in the middle of its work. Put them to `recall`. In our store of 1,600, six of the ten were among the first three results. In a smaller store, expect more. Where the right memory is missing, it often doesn't name its subject.
- **Ask Pensum.** Call `next` for each project. Are the first suggestions what the user would want done first?
- **Give a fresh agent one task.** It gets the ID, a copy of the code and read-only access to both trial stores, for example through a small script that uses the read-only token, but no other context. Ask how it would proceed, which rules it has to follow, what has to be finished first and how it would know when it was done. If it has to guess at something you know or could find out, improve the record.
- **Ask a fresh agent about the past.** What did the user decide about a subject on which they changed their mind? Which idea did they reject? Which rule applies in one project but not in another? Only good stores can answer these, and the answer should name the date and whose word it is.

Correct mistakes in the working files, never in the stores. Then discard the trial and load everything again under new volume names. Repeat this until only questions for the user remain. A fresh agent has to try the stores again only if you changed more than the wording of a few records.

```sh
docker rm -f tabula-fill pensum-fill
for v in "$TV" "$PV"; do
  case $v in *-try-*) docker volume rm "$v" ;; *) echo "$v kept: it isn't a trial's volume" ;; esac
done
```

If you aren't permitted to delete containers, stop them and rename them with `docker rename` instead. The next trial uses new volumes in any case.

### Add a project to stores that are already in use

If Tabula and Pensum already serve another project on this machine, load your records into a copy of the existing stores. Back up both with their own `backup.sh` scripts, each into a folder of its own, set `TV` and `PV` to new names, restore the backups into them, and then start the trial servers with the block above:

```sh
TV=tabula-try-1 PV=pensum-try-1
TABULA_BACKUP_FOLDER=<Tabula's folder> sh tabula/deploy/restore.sh folder <tabula-stamp> "$TV"
PENSUM_BACKUPS=<Pensum's folder> sh pensum/deploy/restore.sh folder <pensum-stamp> "$PV"
```

The argument `folder` restores the copy in your backup directory, and a stamp is the name of a backup without its extension, such as `tabula-20240502T081100Z`. The rest of the procedure is the same, with three differences: don't create a project that already exists, confirm that all existing records are unchanged, and pay special attention to similar global memories, because the user may have stated the same rule in both projects.

## Replacing a map of the code

If your agents used an index or a graph of the code, don't migrate it. It was computed from the files, and Forma computes its own. What does need migrating is anything a person or an agent *wrote* into such a tool: notes, decisions, descriptions of components, reasons given in saved answers. Treat those as memories, and check each against the code as it is today, because notes about code go out of date faster than anything else. [old_sources.md](old_sources.md) says where each tool keeps them.

Forma runs where the code and the agents are, not in a container, and one server handles all projects. Build and start it as its README describes. Forma sets a project up by itself as soon as an agent starts a session in the repository or searches it: it picks a reader for each language it finds, writes them to a file in `~/.forma/projects`, and reads the code in the background. To have a project ready before the agents arrive, run `sh deploy/run.sh add <repository>` in the clone of Forma. A language without a reader can still be searched, but Forma can't say who calls what in it. Connections that are made only by a name, such as a setting and the code that reads it, need the `names` reader, which you add to the project's file yourself; `readers/README.md` and `readers/names/README.md` in Forma's repository show how.

To make sure that nothing the old map could answer is lost, take up to ten questions that your agents really asked it, such as "who calls this function?" or "where is this setting read?", from past conversations. If you find only two, use two. Put them to both, and settle every difference by reading the code. Remove the old map only after that; until Forma is running, it stays. Forma answers through two tools: `grep` takes a pattern, and `searches` takes commands written as in a shell. Both list the callers below the function they find. Before Forma's installer has connected it to your agents, you can ask it, on the system where it runs, with the `call` function from [Loading the trial stores](#loading-the-trial-stores), at `http://127.0.0.1:8771/mcp` and with the token in `~/.forma/token.txt`. It doesn't summarise an architecture or explain a design. If your agents relied on that, the explanation belongs in a memory or in the project's documentation.

## Preparing the agents' configuration

The new stores won't help an agent whose instructions still point to the old ones. Before the switchover, find every file that agents load automatically: instruction files such as `CLAUDE.md`, `AGENTS.md` and `GEMINI.md`, rules, skills, commands, hooks, settings, `.mcp.json`, and the memory directories that some agents keep themselves. Include files that these refer to, scripts that launch agents, Git hooks and scheduled jobs. Search the actual directories instead of relying on a list.

```sh
grep -rnoIiE '<old tool>|<other old tool>|<pattern of the old ids>' <project> ~/.claude* ~/.codex ~/.gemini \
  --exclude-dir=.git --exclude-dir=jobs --exclude-dir=brain --exclude-dir=.tmp --exclude='*.jsonl'
```

Name the folder of every project, and add the settings folders of any other agents you use. This prints only the matching words, not whole lines, because settings files may contain tokens. It skips logs of past sessions, which agents don't load and which would take a long time to search. It doesn't match file names, so also look for files that are named after an old tool:

```sh
find <project> ~/.claude* ~/.codex ~/.gemini -iname '*<old tool>*' -not -path '*/.git/*'
```

Prepare the new version of each file in your working directory, next to a copy of the original, and list the files to be deleted. For each file:

- Treat rules and facts in instruction files like any other memory: check them, move them to Tabula, and remove them from the file, including things like the command that runs the tests. Two copies will eventually disagree.
- Remove the blocks that old tools have written into `CLAUDE.md` and `AGENTS.md` themselves, often between a pair of HTML comments, along with their skills.
- Add one line saying that memories are in Tabula and one saying that tasks are in Pensum. Remove instructions such as "always search the memory first" or "record every step"; the servers tell agents when to use them.
- Remove permissions, deny rules and hooks that belong to the old tools. Delete a hook script only after nothing refers to it any more, and delete a settings or instruction file if nothing is left in it.
- If an agent keeps a memory of its own, such as Claude Code's auto memory, its contents have been through the review like everything else. Delete those files, including the index, or they will compete with Tabula, and ask the user whether to turn the feature off.

**Set the project of every folder.** Use the list you made at the beginning. Without this, agents have to name the project in every call of `next` and `find` as soon as Pensum holds more than one, and Tabula may file a new memory under the wrong one.

- *Claude Code:* in the folder's `.mcp.json`, add a complete entry for each server, with its URL, token and `Project` header, as shown in both README files.
- *Codex:* in the folder's `.codex/config.toml`, add only the header. Codex reads this file only in projects it has been told to trust.

  ```toml
  [mcp_servers.tabula.http_headers]
  Project = "harbour"

  [mcp_servers.pensum.http_headers]
  Project = "harbour"
  ```

- *Antigravity:* there is no such file. Agents name the project in each call of Pensum's `next` and `find` and Tabula's `remember`, and Pensum's hook reminds them of the first two.
- *Others:* set the `Project` header if the client can do that for a single folder. Otherwise, put the project's name in the folder's instruction file.

The permanent tokens don't exist until the switchover, so leave a placeholder for them. If `.mcp.json` is, or could end up, under version control, write `Bearer ${TABULA_TOKEN}` and `Bearer ${PENSUM_TOKEN}` instead of ever storing the tokens in it. Claude Code expands these from the environment it was started in, so the two variables must be set there before the first new session.

If a Claude Code account must not change memories at all, deny it `mcp__tabula__remember`, `mcp__tabula__change`, `mcp__tabula__forget` and `mcp__tabula__link` in its settings before you install the server.

## Switching over

Before you begin, show the user the questions you raised and how each was resolved, what was left out and why, which tasks were cut and into what, the measurements and the results of the sample, which configuration files will change, how long agents will be unable to work, and how to roll back. Tell them, too, that Tabula's installer adds a hook that sends what they write, and the end of the agent's message before it, to a Claude model on their own account, to notice decisions that weren't saved; `tabula/deploy/README.md` has the details. Wait for their approval.

Follow these steps in order, and check the result of each one before you continue. If something goes wrong, roll back rather than improvising a fix halfway through.

1. **Stop all work.** You must be the only agent running, and no scheduled job may write to the old stores.
2. **Make the final backup.** Export the old stores again, and verify the export as you did the first one. Compare it with the export you worked from. Review anything added, changed or finished since then, and update your working files. Expect to find something. This backup is the one that stays, so its folder must be as private as your working directory.
3. **Stop the old servers** and their scheduled jobs. Don't delete them.
4. **Load the final data.** Remove the last trial's containers with `docker rm -f tabula-fill pensum-fill`, and choose the permanent volumes:

   ```sh
   TV=tabula-data PV=pensum-data
   docker volume ls -q | grep -xF -e "$TV" -e "$PV"
   ```

   The second command must print nothing: you load into new volumes only. If Tabula and Pensum are already in use, or an earlier attempt took these names, choose others, such as `tabula-data-2` and `pensum-data-2`. For stores that are already in use, make a backup now and restore it into these volumes. Then start the two temporary servers on them, load the data, and repeat the dates, the comparison and the measurements. If something goes wrong here, start this step again under other names, and don't delete anything.
5. **Start the permanent servers** on these volumes. Create their tokens as described in the README files. If Tabula and Pensum were already running, keep their existing tokens, and first put their containers aside. Each keeps its image and its volume, so you can roll back to it, and the file tells you which they were:

   ```sh
   docker inspect -f '{{.Name}} {{.Config.Image}} {{range .Mounts}}{{.Name}}{{end}}' tabula pensum | tee servers-before.txt
   docker stop tabula pensum
   docker rename tabula tabula-before
   docker rename pensum pensum-before
   ```

   Then, in either case:

   ```sh
   docker rm -f tabula-fill pensum-fill
   docker volume inspect -f '{{.Name}}' "$TV" "$PV" &&
     TABULA_CREDENTIALS=<folder> sh tabula/deploy/run_live.sh "$TABULA" "$TV" &&
     PENSUM_CREDENTIALS=<folder> sh pensum/deploy/run.sh "$PENSUM" "$PV"
   docker inspect -f '{{.Name}} is on {{range .Mounts}}{{.Name}}{{end}}' tabula pensum
   ```

   The last command must name the volumes you have just loaded. If a name were wrong and nothing checked it, both scripts would start on a new, empty volume without a word.

6. **Update the agents' configuration.** Save the original files, put the prepared ones in place, fill in the token placeholders, and run the installers on the system where the agents run. Each installer handles its own server and hooks and nothing else, so you can run them in any order, and add or remove one without affecting the others. The optional last argument names an old MCP server whose entries should be removed. Each installer accepts one name, so give Tabula's installer the name of the old memory server and Pensum's the name of the old task server.

   ```sh
   TABULA_CREDENTIALS=<folder> sh tabula/deploy/install.sh show <old memory server>
   PENSUM_CREDENTIALS=<folder> sh pensum/deploy/install.sh show <old task server>
   ```

   `show` only prints the planned changes. Review them, then run both commands again with `put` instead of `show`. The installers then ask each agent to call the server, and every one must report `answered`. Forma's installer works the same way, without a credentials variable. Connect any other MCP client by hand. If you use Codex, open `/hooks` in it, look at the new hooks and trust them; it doesn't run them before that.
7. **Start a new session.** If `.mcp.json` refers to `TABULA_TOKEN` and `PENSUM_TOKEN`, set them first. Running agents, including you, still have the old tools loaded, so write down the remaining steps, and ask the user to close your session and point a new one to them. In the new session, save a test memory, find it with `recall`, remove it with `forget`, and call `next`. Do this in one folder of each project, and check that `next` shows that project's items without being told its name (in Antigravity, name it).
8. **Check for leftovers.** Repeat the search from the previous section until it finds only historical records. Before it first changes a settings file, each installer saves a copy named `<file>.before-tabula`, `<file>.before-pensum` or `<file>.before-forma`. The copy of a project's `.mcp.json` is in `~/.claude`, with the project's path in its name. These copies may contain tokens and the old tools' entries. The installer's `out` command deletes them, but `put` leaves them there, so delete them yourself, one by one rather than with a wildcard, once everything works.

To roll back before agents have written to the new stores, run `install.sh out` for every server you installed, restore the original configuration files, stop the new servers with `docker stop tabula pensum`, and start the old servers and their scheduled jobs. The installer's `out` command removes the new entries but doesn't restore the old ones, so you need your own copies. If Tabula and Pensum were running before the migration, start their old containers again:

```sh
docker rename tabula tabula-new
docker rename pensum pensum-new
docker rename tabula-before tabula
docker rename pensum-before pensum
docker start tabula pensum
```

Once agents have written to the new stores, you will also have to carry their work back by hand. To find all of it, copy both databases again as described in [Verifying the result](#verifying-the-result) and run your comparison program: whatever now differs from your files was written since. Don't rely on `list` in Tabula and `find` in Pensum for this. They show new records first, but not changes to older ones.

## After the switchover

**Back up regularly.** Both `deploy/README.md` files explain under "Back up" how to install a copy of the backup scripts in `/usr/local/lib`, so that the backups no longer need your clones. Install both copies, and give each tool a [private](#prerequisites) backup folder of its own. Both keep their records in a file called `backups.manifest`, and in a shared folder Pensum would count Tabula's backups as its own and delete its older ones too early. Tabula's copy comes with a systemd timer, and the same timer backs up Pensum if you add this line to `/etc/tabula/backup.env`, quotation marks included:

```sh
TABULA_BACKUP_SECOND='PENSUM_BACKUPS="<existing folder for Pensum>" sh /usr/local/lib/pensum-backup/backup.sh'
```

Run it once by hand, then look in `backup.log` in Tabula's folder for two lines: one with `OK` and the number of memories, for Tabula, and one with `second command OK`, for Pensum. Check the next day that it also ran on schedule.

**Keep the records true.** What you have built starts to decay as soon as people use it, and most of that can be prevented by one habit: a record changes at the same moment as the thing it describes. A task is claimed when somebody starts on it, corrected when something turns out to be different, completed when the work is in, and closed when a decision makes it unnecessary. When the user decides something new, change the memory, and then ask Pensum's `find`, with `memory` set to its ID, which tasks rest on it. A new memory gets its source and its links straight away. Correct the text itself instead of adding a comment that contradicts it.

After about a week, take the measurements again, and look at what has changed since the migration. In our case, 18 of the 22 memories saved in the first hours after the switchover had no links.

**Cut tasks that were loaded as they were.** If your tasks came into Pensum one to one, or an umbrella task turns up later, cut it in the running store. Go through the open tasks project by project (`find` with `kind`, `state` and a high `limit`, and no questions), judge each as described in [Cut the work anew](#cut-the-work-anew), and leave alone those that somebody is working on until they are given back. For each one that holds several results:

1. Call `claim` on the old task, so that nobody starts on it while you cut it.
2. If the pieces need an epic of their own, call `add` for it, in the place where the old task stands.
3. Call `add` for each piece, with its own fields, priority and `memories`. Put what it has to wait for in `depends_on`, and the items that waited for the old task and need this piece in `makes_possible`.
4. Call `read` on the old task again and compare: everything it asks for, and every comment that still matters, must have a place in a piece.
5. Call `close` on the old task, with a `reason` that says it was cut and names the new IDs. Do this last, because nothing waits for a closed item any more. It keeps its text and history.

Parts of one result that were loaded as separate tasks don't need this. Merging them in the running store is more work than it saves; give them to one agent together.

**Clean up last.** Leave the old servers stopped until you have seen a scheduled backup succeed. Then give the user a list of everything that remains of the old system, including containers, volumes, programs and directories, and delete only what they approve. A tool's folder in the home directory often holds the data of every project, also of those you haven't migrated. Then delete your own working copies as well: `old.jsonl`, the copies of old databases, the collected messages and the trial tokens. They contain every secret the old stores did. Keep the final backup even after everything else is gone. It replaces the first one, and only the user can decide to delete it.
