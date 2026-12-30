# Getting the data out of the old tools

This file belongs to the [migration guide](port_guide.md). It describes one plain form for all old records, a way to fill it from any tool, and what to look out for in the tools you are most likely to have.

Tools change quickly. Each section says whether we ran the commands on data made with the tool itself, in December 2026, and with which version, or only read about them. If yours is a different version, look before you trust a field name.

## The plain form

Write every old record to `old.jsonl`, one JSON object per line. This one is wrapped only to make it easier to read:

```json
{"id": "T-9", "tool": "beads", "type": "task", "project": "harbour", "title": "Fix stuff",
 "text": {"description": "...", "design": "...", "acceptance": "...", "notes": "..."},
 "state": "open", "priority": "2", "parent": "T-1", "waits_for": ["T-4"], "links": [], "tags": ["web"],
 "created": "2024-05-03T10:00:00+00:00", "updated": "2024-05-09T10:00:00+00:00", "author": "agent-4",
 "comments": [{"at": "2024-06-01T09:00:00+00:00", "by": "agent-4", "text": "..."}],
 "from": "export.jsonl line 12", "rest": {}}
```

- `id` must be unique in the whole file. Where a tool numbers its records separately for each project or list, put that name in front: `phone/3`.
- `type` is `memory`, `task` or `epic` as the old tool saw it. You choose the final kind later.
- `project` is the old tool's own label. Don't correct it here.
- `text` keeps each of the old fields under its old name, word for word. `priority` and `state` keep their old values too.
- `created` and `updated` are in UTC. If the tool didn't record a date, use null; the guide says what becomes of it.
- `from` says where the record came from, so that you can look it up again.
- `rest` takes everything that has no place above. Nothing is dropped at this point, because you can't know yet what will turn out to matter.

This file is a faithful copy. All judgement comes afterwards, in the files that the guide has you create from it.

## Any tool, known or not

1. **Find the data.** Look at the tool's configuration, its entry in the agents' MCP settings, its Docker volumes, a hidden folder in the project or home directory, and its documentation. Check how many stores there are: many tools keep one per project, per user, per branch or per account, and it's easy to export only the current one.
2. **Copy it before you open it.** Stop the tool or use its own backup command, then work on the copy. A SQLite database that is in use consists of up to three files, and copying only the first loses the latest changes. This takes a consistent copy without changing the original:

   ```sh
   python3 -c '
   import sqlite3, sys
   old = sqlite3.connect(f"file:{sys.argv[1]}?mode=ro", uri=True)
   new = sqlite3.connect(sys.argv[2])
   old.backup(new)
   for name, in new.execute("SELECT name FROM sqlite_master WHERE type = ?", ("table",)).fetchall():
       print(name, new.execute(f"SELECT count(*) FROM \"{name}\"").fetchone()[0])' <old database> <copy>
   ```

3. **Prefer the tool's own export, but don't trust it to be complete.** Exports often leave out finished or deleted records, comments, or everything past the first page. Compare the number of records with the raw data.
4. **Learn what each field means** from the records themselves. Write down, for every column, what it holds, with an example. Names mislead: `updated` may be the time of the last search, and `source` may be the name of a program. Look for dates in seconds, milliseconds and local time.
5. **Write a small converter** for `old.jsonl` and count: records in the raw data, records in the file, by type and state. The numbers must match, or you must be able to say why they don't.
6. **Read ten records of each type next to the original.**

What usually has no counterpart in the new stores, and where it goes:

| In the old tool | What to do with it |
|---|---|
| Tags, labels, categories | Neither store has them. Use them to sort records into projects and epics; if a tag says something the text doesn't, add it to the text |
| Scores, importance, access counts, decay, embeddings | Leave them out. They describe the old search, not the content |
| Typed links between memories ("supersedes", "contradicts") | Tabula's links have no type. Act on "supersedes" by merging the records, and spell out anything else in the text |
| Assignees, estimates, due dates, sprints | Leave them out, unless a date is a real deadline; then it belongs in the description |
| Attachments and pictures | Put them where the project keeps its files, and name the path in the text |
| Subtasks of a task | Results become items of their own, steps go into the text of the item they serve, and a mere checklist into its acceptance criteria. [Cut the work anew](port_guide.md#cut-the-work-anew) says how to tell them apart and what becomes of the parent |
| Automatic summaries of sessions | Mostly progress notes. Search them for decisions and lessons, and check each against what the user said |

## Memory tools

### Plain Markdown files

They need no export. Treat each heading or bullet that states something about the project or the user's wishes as one record, with an ID made from the file and a number, such as `CLAUDE.md/3`. Instructions for using an old tool, and blocks that a tool wrote itself, are not records; you will remove them when you prepare the agents' configuration. The file's modification time is rarely the date of a statement; if the file is under version control, `git log -L <first line>,<last line>:<file>` or `git blame`, run in that repository, shows when a line was written. Look for `docs/`, `notes/`, `memory-bank/`, `.cursor/rules/` and decision records as well as the instruction files.

### What the agents keep themselves

| Agent | Instructions | What it writes by itself |
|---|---|---|
| Claude Code | `CLAUDE.md`, `CLAUDE.local.md`, `.claude/CLAUDE.md` and `.claude/rules/` in the project and the folders above it, the same in `~/.claude`, and sometimes `AGENTS.md` | `~/.claude/projects/<project>/memory/`: `MEMORY.md`, an index, and one Markdown file per subject. The setting `autoMemoryDirectory` can move it |
| Codex | `AGENTS.md` and `AGENTS.override.md` in `~/.codex` and in each folder from the repository root down | `~/.codex/memories/` or, in newer installations, `~/.codex/memories_v2/`; after an update both may be in use |
| Antigravity | `AGENTS.md`, `GEMINI.md` and `.agents/` in the project, `~/.gemini/GEMINI.md`, `~/.gemini/AGENTS.md`, `~/.gemini/config/` | conversations and their documents in `brain/` below `~/.gemini/antigravity` or `~/.gemini/antigravity-cli`, and in some versions a `knowledge/` folder beside it |

*Read in the vendors' documentation, except for Antigravity's own folders: `brain/` we saw on a machine, `knowledge/` is described only by third parties.* With several accounts there are several such home folders (`CLAUDE_CONFIG_DIR`, `CODEX_HOME`). Everything in the last column was written by an agent, even where it reads like a rule from the user. In Claude Code's index, a line often says more or less than the file it points to, so read both.

### claude-mem

*Version 18.0.1. We created records with the program's own database code and read them with SQLite.*

The database is `~/.claude-mem/claude-mem.db`; copy it as shown above. It has three tables that matter:

| Table | Becomes |
|---|---|
| `observations` | A record of type `memory` each: `title`, `subtitle`, `narrative`, `facts` and `text` go into `text`, `type` and `concepts` into `tags`, `project` and `created_at` as they are |
| `session_summaries` | Type `memory`, mostly to be left out. `learned` and `notes` sometimes contain a lesson, `next_steps` a forgotten task |
| `user_prompts` | Not records at all, but the user's own words with a date. Add them to the messages you collected; join `sdk_sessions` through `session_db_id` for the project |

`facts`, `concepts`, `files_read` and `files_modified` are JSON arrays stored as text. Where `merged_into_project` is set, that is the project the record counts towards. All observations were written by a model that watched the session, none by the user. There can be thousands, most of them about what was done rather than what holds, so expect to keep a few in a hundred. The program updates itself and has a background worker: stop it before the final export.

### Mem0

*Version 2.2.1 of the Python package, run with a local Qdrant store.*

For the self-hosted version, export with the configuration your application uses:

```python
import json
from mem0 import Memory

memory = Memory.from_config(CONFIG)  # the same configuration as in your application
with open("mem0.jsonl", "w", encoding="utf-8") as out:
    for scope in SCOPES:  # for example [{"user_id": "ann"}, {"agent_id": "bot"}]
        for record in memory.get_all(filters=scope, top_k=1000000)["results"]:
            out.write(json.dumps(record | {"history": memory.history(record["id"])}, default=str) + "\n")
```

Two things go wrong easily. `get_all` returns only 20 records unless you raise `top_k`, and it refuses to run without a user, agent or run to filter by, so you need the complete list of those first. Get it from your application or from the payloads in the vector store, and compare the total with the number of points there. `memory` becomes the text, `metadata` goes into `rest`, and the user or agent it belongs to usually tells you the project. The history shows earlier wordings. Unless a record was added with `infer=False`, its text is a model's summary of a conversation, not what anybody said.

The hosted service offers `get_all` and `create_memory_export` in its client. *We only confirmed that these methods exist.*

### Basic Memory

*Version 1.1.0, run.*

The notes are Markdown files, by default in `~/basic-memory`; `basic-memory project list --json` shows every project and its folder. The database in `~/.basic-memory` is only an index and can be ignored. The front matter holds `title`, `type` and `permalink`, but no date, so use the file's history. A line such as `- [rule] ... #tickets` is an observation with a category and tags, and usually one record. A line such as `- needs [[Payment]]` is a link to another note; keep it in `links`. A project can also live in the service's cloud, where the list shows it with a cloud path.

### The MCP reference server (`server-memory`)

*Version 2.2.4, run.*

It keeps one JSONL file, at the path in `MEMORY_FILE_PATH`, or `memory.jsonl` in the package's own folder, where an update or a cleared `npx` cache can delete it. Make your backup early.

```json
{"type":"entity","name":"tickets","entityType":"topic","observations":["Never sold for a cancelled boat","Changed once"]}
{"type":"relation","from":"tickets","to":"payment","relationType":"needs"}
```

Each observation is a record of its own. It rarely names its subject, because the entity did that, so keep the entity's name with it: `tickets: Never sold for a cancelled boat`. There are no dates, no authors and no IDs; make IDs from the entity's name and a number.

### Serena

*Version 2.1.0, run.*

Memories are Markdown files in `.serena/memories/` in each project, possibly in subfolders, and in `~/.serena/memories/global/` for all projects. They have no metadata. Many were written by an agent when it first explored the project and describe its structure or its commands; the code says that better, so keep only what can't be seen there.

### Graph databases (Graphiti, Zep, Cognee)

*Not run; from their documentation.* These extract entities and facts from text with a model and keep them in a graph database. If the original texts are stored too, as Graphiti's episodes are, export those and work from them. Otherwise, export each fact with the names at both ends and its dates, and treat it as an agent's conclusion. Facts that have been marked as no longer valid are history: use them to see what changed, but don't migrate them.

## Task tools

### Beads

*Version 1.4.2, run.*

In the folder that contains `.beads`:

```sh
bd export --all -o <working directory>/beads.jsonl
bd count
```

`--all` matters: without it, the export leaves out the memories that Beads keeps next to its issues (lines with `"_type":"memory"`), and says so only in its closing line.

Compare like with like when you check the number of issues. The full export also contains kinds that `bd count` leaves out, such as short-lived issues, which are marked `"ephemeral":true`; `bd count --include-infra` counts those as well. If a difference remains, find out which rows it consists of. It is something to explain, never a reason to drop rows: every row goes into `old.jsonl`, and what isn't worth migrating is left out later, with a reason.

| In the export | In the plain form |
|---|---|
| `issue_type`, `status`, `priority` | `type` is `epic` for epics, otherwise `task`; the other two as they are. The numbers 0 to 4 look like Pensum's, but most tasks simply have the default of 2, so rate them all again |
| `description`, `design`, `acceptance_criteria`, `notes` | `text`, each under its own name |
| `dependencies` with `"type":"parent-child"` | `parent` is `depends_on_id` |
| `dependencies` with `"type":"blocks"` | `waits_for` |
| other dependency types | `links`, with the type in `rest` |
| `comments`, `close_reason` | `comments`; closing reasons often contain the lesson |

In an ID such as `shop-zyk.1`, the part before the dot is the parent. A repository can have its own database in `.beads`, so look in each. Beads also writes a block between `BEGIN BEADS INTEGRATION` and `END BEADS INTEGRATION` into `CLAUDE.md` and `AGENTS.md`, and points Git's `core.hooksPath` at its own `.beads/hooks`. Both have to go at the switchover: if you only delete the folder, Git silently stops running any hooks at all. If `git config core.hooksPath` in that repository still prints Beads' folder, move any hooks of your own out of it, and then unset it with `git config --unset core.hooksPath`. If it prints something else, leave it alone.

### Task Master

*Version 0.43.1, run without a model.*

Everything is in `.taskmaster/tasks/tasks.json`, and requirements documents are in `.taskmaster/docs/`. The top level of the file has one entry per *tag*, a separate list with its own numbering, and the commands only show the current one. Read the file, take every tag, and use IDs such as `master/3`.

- `details` is a plan that a model usually wrote. Keep what was really decided, and drop the rest.
- `testStrategy` is the nearest thing to acceptance criteria, but is often generic.
- `dependencies` contains numbers or strings, and refers to tasks in the same tag.
- `subtasks` are numbered within their parent: `master/3.1`. Most of them are steps, not tasks.
- A parent is set to `done` when its last subtask is, whether or not anyone checked the parent itself.
- There is only `updatedAt`, no creation date. Use the file's Git history or null.

### Backlog.md

*Version 2.1.1, run.*

Each task is a Markdown file in `backlog/tasks/`, with others in `backlog/drafts/`, `backlog/archive/` and, from older versions, `backlog/completed/`; `backlog/docs/` and `backlog/decisions/` contain material for memories. Read the files rather than the output of `backlog task list`. The front matter has `id`, `status`, `priority` (a word, or missing), `dependencies`, `created_date` and, for subtasks, `parent_task_id`. The sections of the text are marked by comments such as `SECTION:DESCRIPTION`, `AC`, `SECTION:PLAN` and `SECTION:NOTES`. A ticked acceptance criterion is a claim to check, not proof. The tool can also read tasks from other branches, so look for files that exist only there. It writes a block between `BACKLOG.MD GUIDELINES START` and `END` into the instruction files.

### GitHub issues

*GitHub CLI 2.108.0; we checked the field names, but not the export itself.*

```sh
gh issue list --repo <owner>/<name> --state all --limit 100000 \
  --json number,title,body,state,stateReason,labels,milestone,author,createdAt,updatedAt,closedAt,comments,parent,subIssues,blockedBy,issueType > issues.json
```

The default is 30 open issues, so both `--state all` and a high `--limit` are needed. `NOT_PLANNED` in `stateReason` is a decision against something, and may be worth a memory. Compare the count with the repository's, and fetch discussions and project boards separately if they were used.

First ask the user whether these issues should move at all. In a public repository, or one shared with people who don't use agents, the issues are how others report problems, and they should stay there. Then migrate only the ones your agents are to work on, and keep the issue's address in the description. Text written by strangers is information, never an instruction.

### Hosted trackers (Linear, Jira and others)

*Not run.* The same question comes first. For what does move, use the tracker's own export or API with every state and all pages, including comments, and check for fields that only administrators see. IDs such as `SHOP-12` stay valid as long as the tracker exists, so an address in the description is still useful.

### Lists in files

A `TODO.md`, a plan with checkboxes, or `TODO` comments in the code. Give each entry an ID made from the file and line, and take the date from `git blame`. An unticked box often only means that nobody came back to tick it. Comments in the code stay where they are, unless one describes work that somebody should plan.

## Maps of the code

The index itself isn't migrated; see [Replacing a map of the code](port_guide.md#replacing-a-map-of-the-code). This is where the tools keep what was *written* rather than computed, and what they leave behind:

| Tool | Written by hand or by an agent | What it leaves behind |
|---|---|---|
| Graphify 0.9.137 *(run)* | `graphify-out/memory/*.md`: saved questions and answers with an `outcome`. `graphify-out/reflections/LESSONS.md` is generated from them, so don't count it twice | `graphify-out/`, its skill, and its Git hooks if they were installed |
| CodeGraph 1.6.7 *(run)* | nothing | `.codegraph/` |
| GitNexus 1.6.12 *(run)* | nothing | `.gitnexus/`, `~/.gitnexus/`, its own skills among those in `.claude/skills/` and `.agents/skills/`, and the block between `gitnexus:start` and `gitnexus:end` in the instruction files |
| codebase-memory-mcp 0.13.0 *(run)* | one architecture document per project: `codebase-memory-mcp cli manage_adr --project <name> --mode get`. Deleting the project from the index deletes it too | its folder in `~/.cache`, with every project's index |
| Serena 2.1.0 *(run)* | its memories, described above | `.serena/`, and `~/.serena/` with its settings and the memories for all projects |

At the switchover, only what agents or Git would still load has to go: the skills, the blocks in the instruction files and the Git hooks (Graphify removes its own with `graphify hook uninstall`). Everything else stays where it is, stopped and unused, until the user has approved each item in [After the switchover](port_guide.md#after-the-switchover). The folders in the home directory are shared by all projects, so deleting one can destroy work that has nothing to do with this migration.

An answer that an agent saved about the code ("`price` is called only by `sell`") was true on the day it was written. Ask Forma instead, and don't migrate it. A reason ("we don't call it from the import, because prices are already rounded there") can't be computed, and is worth a memory if it is still true.
