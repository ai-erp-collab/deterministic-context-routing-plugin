# Upgrade: an existing workspace

The workspace already has its rules and module registry. The upgrade
adds or refreshes the integrity tool, the `kb` skill, the hooks, and the
tool's project data, without overwriting anything the project edited.

Use the tool shipped with this plugin, so a workspace that has no
`tools/kb/` yet can still be upgraded. Below, `<kb>` stands for
`assets/workspace/tools/kb/kb.py` in this skill's folder, and
`<workspace>` for the workspace root. Use `python3` or `py -3` where `python` is
missing or older than 3.9 (the tool needs Python 3.9 or later).

1. Preview: `python -B "<kb>" upgrade --dry-run --root "<workspace>"`
   (quote both paths; `-B` keeps Python cache files out of the plugin).
   - "up to date": no files or migrations to apply; go on with step 5
     (the workspace can still be over its always-read budget).
   - Otherwise it prints a plan: files to add or replace, project-edited
     files that get a `<file>.new` beside them, the managed block in the
     rules files, hook entries to merge, data migrations, legacy
     `[[...]]` links it will convert or leave as issues, links in
     `AGENTS.md` and session logs that will not open, and questions.
2. Show the plan to the user, including both link lists: the
   conversions rewrite links across the wiki, and the broken links
   become blocking issues. **ASK** each question it lists:
   - evidence folders per module (table exports, library sources, usage
     examples, documents), passed as `--set-evidence <Module>=<path>;<path>`,
     or `--set-evidence <Module>=` for none;
   - a shared evidence folder for the whole workspace, if any, passed as
     `--set-shared-evidence <path>;<path>`.
3. When the user approves, run the same command with the answers and
   `--yes` instead of `--dry-run`. It snapshots the workspace into
   `.kb/backups/` first and can resume if interrupted.

The user asked for the upgrade, so finish the whole job in this session
without handing steps back to them. Ask only where a line below says
**ASK**.

4. Merge every `<file>.new` yourself. Read both versions, keep the
   project's edits, bring in what the shipped version adds, write the
   result to the file and delete the `.new`. **ASK** only when both
   versions change the same lines in ways that cannot both stand.
5. From the workspace root run `python tools/kb/kb.py fix --safe`, then
   `python tools/kb/kb.py check`.
6. If the check lists issues 18-23 or `python tools/kb/kb.py budget`
   shows a file or start path over budget, run the always-read repair
   now: the `kb` skill's always-read budget procedure, all of its
   steps, including the second plan pass. Decide the flagged plan items
   yourself; **ASK** only about an item you cannot place.
7. Fix the remaining check issues that have one clear fix; list the
   rest.
8. Report to the user in a few lines: version before and after, files
   merged, start path sizes before and after, issues left, and the undo
   commands (`kb undo <run-id>` for a budget run,
   `kb upgrade --rollback` for the whole upgrade).
9. Claude Code gets `kb` and the other skills from this plugin. Codex,
   Cursor, OpenCode, Antigravity and Hermes read `.agents/skills/` as
   project skills (Hermes after `hermes skills trust`). Codex users:
   tell them to trust the project hooks with `/hooks`. Old `skills/` and
   `.codex/skills/` copies are moved or removed by the upgrade; merge any
   it kept (listed as `kept ...` lines) the same way as in step 4.

Record the upgrade at the top of root `session_state.md`:

```
## YYYY-MM-DD - workspace upgraded
- Last active module: `<module, or none>`.
- Workspace docs: <version before -> after; files merged; budget runs>.
- Verification: <kb check summary line>.
- Next useful action: <open issues, or the next real task>.
<!-- AGENT-SESSION-STOP -->
```

If the upgrade stops partway, run step 3 again; finished steps are
skipped. To undo it, `python tools/kb/kb.py upgrade --rollback`
restores the snapshot; it refuses and lists the files when anything
changed after the upgrade.
