# Migrating to Tabula, Pensum and Forma

Each of the three tools has a migration guide of its own, in its own repository. Give the one you need to the agent that
leads the move. Each is complete by itself, so you don't need the other tools for it.

- [Migrating to Tabula](https://github.com/debuggin/tabula/blob/main/docs/migrating.md)
  brings in memories: rules, decisions and lessons from another memory tool or from plain files.
- [Migrating to Pensum](https://github.com/debuggin/pensum/blob/main/docs/migrating.md)
  brings in tasks from another task tool, an issue tracker or a list, and cuts them anew where they need it.
- [Migrating to Forma](https://github.com/debuggin/forma/blob/main/docs/migrating.md)
  replaces an index or a graph of the code.

## If your old tool held memories and tasks together

Some tools keep both, Beads for example. Then use two guides, Tabula's for the memories and Pensum's for the tasks. Each
moves only its own half and leaves the other where it is.

Make one full backup before you start, and work from it for both. If you move both to our tools, move the memories first,
because Pensum's tasks can then refer to them by their new IDs. Stop the old tool, and take its server out of your agents'
settings, only after both halves have arrived. If you move just one half, the old tool stays in service for the other.

The licence is Apache 2.0.
