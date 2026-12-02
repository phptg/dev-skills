# Changelog

[IMPORTANT] Only add entries for changes affecting production code. This also includes changes to `composer.json`
sections that affect production code (e.g. `require`). Changes to tests, CI, dev tooling, or other non-production files
must not be recorded in the changelog.

If the package has no releases yet, do not add any entries to `CHANGELOG.md`.

File `CHANGELOG.md`. Entries are grouped under a version heading: `## <version> under development` for an unreleased
version, `## <version> <date>` for a released one, e.g. `## 0.24.2 November 24, 2026`. Example:

```
## 0.25 under development

- New #211: Add `InputMediaVoiceNote`, `InputRichMessageMedia`, `Community` and
  `CommunityChatAdded` types.
- Chg #241: Throw `InvalidArgumentException` on a negative `timeout` in `GetUpdates`.
```

- Types: **New** (novel features), **Chg** (general modifications), **Enh** (improvements to existing
  functionality), **Bug** (defect fixes)
- Removing a dependency (e.g. from `composer.json` `require`) is recorded as **Enh**, not **Chg**
- Within a version section, order entries by type: New, Chg, Enh, Bug
- Group related changes into a single entry, e.g. several types added together become one **New** entry, as in the
  example above
- Names of classes, fields, parameters and methods are the **PHP** names (camelCase), not the Bot API ones
- Wrap an entry at 120 characters, indenting continuation lines by two spaces
- `#number` — issue or PR number
- Multiple issue/PR numbers may be listed for one entry, separated by commas (e.g. `#number1, #number2`)
- To find the number for `#number`: first check whether a PR already exists for the current branch
  (e.g. `gh pr view --json number -q .number`); if it does, use that PR's number. Otherwise, find the next free issue/PR
  number.
- If the file has no "under development" version section, add a new one at the top, right after the title heading
  and before any existing version sections
