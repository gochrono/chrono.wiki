The development roadmap. Make sure to read this before you request a new feature.

### CLI ###

- Configurable colors
- Add `--no-color` flag
- Add filtering by project to `log` command
- Add filtering by project to `report` command
- Add filtering by tags to `report` command
- Add config file support for storage format
- add `--from` & `--to` flags to `log`
- add `--from` & `--to` flags to `report`
- Add `export` command group for exporting to JSON or external service (like Zoho Projects)
- Add `import` command group for importing from JSON or Msgpack files (useful for when switching between storage formats)
- Add bash completion script
- Add zsh completion script
- In `status` command, show date in format HH:MM:ss yyyy-mm-dd if its been over a day, otherwise show humanized format

### Architecture ###

- Refactor storage system to reuse Frames
- Switch to GetStorage (returns StateStorage & FramesStorage)
- Switch to SaveStorage?

### Meta ###

- Add contributors guide & guidelines
- Add Issue template
- Add Feature Request template

### Future Plans ###

- Add sync command for interacting with server (for central storage of frames)

