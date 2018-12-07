The development roadmap. Make sure to read this before you request a new feature.

### CLI ###

- ~~Add interval rounding~~
- ~~Add report command for getting total time spent on projects~~
- Configurable colors
- Add `--no-color` flag
- ~~Add filter by tags to log~~
- ~~Pass format string to `status`~~
- Add `projects` command for viewing a list of all used projects
- Add filtering by project to `log` command
- Add config file support for storage format
- Add `export` command group for exporting to JSON or external service (like Zoho Projects)
- Add `import` command group for importing from JSON or Msgpack files (useful for when switching between storage formats)
- Add bash completion script
- Add zsh completion script
- In `status` command, show date in format HH:MM:ss yyyy-mm-dd if its been over a day, otherwise show humanized format
- Add `remove` command to delete frames
- Add `clear` command to drop current state without creating a new frame

### Architecture ###

- ~~Switch to Go Modules (remove dep)~~
- Allow different storage formats (start with Msgpack or JSON)
    - ~~start~~
    - ~~stop~~
    - ~~log~~
    - ~~status~~
    - edit
    - report
    - notes
    - tags

### Meta ###

- Add contributors guide & guidelines
- Add Issue template
- Add Feature Request template
- Fix preview.gif (scale up to actually show text)

### Future Plans ###

- Add sync command for interacting with server (for central storage of frames)

