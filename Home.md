# neet

* neet is a terminal app for cleaning and managing your Mac. It moves files to the Trash, never deletes them, and shows every path before anything moves.
* This wiki is a map. Every doc lives in the [repository](https://github.com/ado11231/neet/tree/master/docs), and the links here point there, so there is only one copy to keep current.
* The sidebar links every doc and section.

## Contents

1. [Start Here](#start-here)
2. [Find The Right Doc](#find-the-right-doc)
3. [Common Questions](#common-questions)
4. [Project Links](#project-links)

## Start Here

1. Install neet with the install script, or with `cargo install neet`. The steps are in the [README](https://github.com/ado11231/neet#install).
2. Give your terminal Full Disk Access for a full scan. See [Notes](https://github.com/ado11231/neet#notes) in the README.
3. Run `neet`. Use the arrow keys, `Enter` to open a screen, `Esc` to go back, `?` for help, and `q` to quit.

## Find The Right Doc

| If You Want To Know | Read |
| --- | --- |
| What neet does, and what is planned | [Features](https://github.com/ado11231/neet/blob/master/docs/FEATURES.md) |
| How a screen works, and its keys | [Interface](https://github.com/ado11231/neet/blob/master/docs/INTERFACE.md) |
| What neet may change, and what it refuses | [Safety](https://github.com/ado11231/neet/blob/master/docs/SAFETY.md) |
| What is done, and what comes next | [Roadmap](https://github.com/ado11231/neet/blob/master/docs/ROADMAP.md) |
| How the code is organized | [Architecture](https://github.com/ado11231/neet/blob/master/docs/ARCHITECTURE.md) |
| How to write or change the docs | [Docs Guide](https://github.com/ado11231/neet/blob/master/docs/README.md) |

## Common Questions

| Question | Answer |
| --- | --- |
| Can neet delete my files permanently? | Your files, no. They go to the Trash, and Put Back restores them. Simulator runtimes and Docker data cannot go to the Trash, so their own tools remove them, only after a red question that says so. See [The Promises](https://github.com/ado11231/neet/blob/master/docs/SAFETY.md#the-promises). |
| Which folders can Deep Clean touch? | Only a short fixed list of cache, log, and build folders. See [Allowed Folders](https://github.com/ado11231/neet/blob/master/docs/SAFETY.md#allowed-folders). |
| Which folders are never touched? | Your own files, cloud files, keychains, and SSH keys, among others. See [Protected Folders](https://github.com/ado11231/neet/blob/master/docs/SAFETY.md#protected-folders). |
| What does each cleanup rule remove? | See [Built In Rules](https://github.com/ado11231/neet/blob/master/docs/FEATURES.md#built-in-rules) and [Risk Levels](https://github.com/ado11231/neet/blob/master/docs/FEATURES.md#risk-levels). |
| Can I write my own rules? | Yes, in `~/.config/neet/rules/`. See [Cleanup Rules](https://github.com/ado11231/neet/blob/master/docs/SAFETY.md#cleanup-rules). |
| What does Remove App take? | Only files found by exact name in listed Library folders. See [App Removal](https://github.com/ado11231/neet/blob/master/docs/SAFETY.md#app-removal). |
| Why does the scan say "at least"? | macOS blocked some folders. Turn on Full Disk Access, then see [Skipped](https://github.com/ado11231/neet/blob/master/docs/INTERFACE.md#skipped). |
| Why can I not clean from Disk or Large Files? | They are view only, so looking never changes a file. Clean from Quick Clean or Deep Clean, which show every path and ask first. See [Quick Clean](https://github.com/ado11231/neet/blob/master/docs/INTERFACE.md#quick-clean). |
| Why is my free space different from Finder? | Finder adds purgeable space, which macOS clears on its own when space runs low. Home shows both numbers. See [Home](https://github.com/ado11231/neet/blob/master/docs/INTERFACE.md#home) and [Terms](https://github.com/ado11231/neet/blob/master/docs/FEATURES.md#terms). |

## Project Links

| Link | What It Has |
| --- | --- |
| [Releases](https://github.com/ado11231/neet/releases) | Downloads for Apple silicon and Intel, and the install script. |
| [crates.io](https://crates.io/crates/neet) | The published package for `cargo install neet`. |
| [Issues](https://github.com/ado11231/neet/issues) | Bugs and planned work. |
| [Milestones](https://github.com/ado11231/neet/milestones) | Issues grouped by roadmap milestone. |
