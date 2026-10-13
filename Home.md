<h1 align="center">neet</h1>

* Start here to install and use neet.
* Links to the docs kept in the repository.

```text
           ⣦⡀              ⣠⡆       Z
          ⢸⣿⠻⣦⣀         ⢀⣠⡾⢻⣿     z
          ⣾⡏ ⠈⠻⣷⣶⣿⣿⣿⣿⣿⣷⣶⡿⠋ ⠈⣿⡆  z
         ⢰⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣷
         ⣼⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⡄
         ⣿⣿⣿⠻⣿⣿⣿⡿⢻⣿⣿⣿⣿⠻⣿⣿⣿⡿⢻⣿⣿⡇
         ⢻⣿⣿⣦⣌⣉⣉⣤⣾⣿⣿⣿⣿⣦⣌⣉⣉⣤⣾⣿⣿⠃
          ⠻⣿⣿⣿⣿⣿⣿⣿⣷⡄⣴⣿⣿⣿⣿⣿⣿⣿⡿⠃
           ⠈⠛⠿⣿⣿⣿⣷⣭⣼⣬⣵⣿⣿⣿⡿⠟⠋
             ⣠⣶⣭⣭⣛⣛⣛⣛⣛⣫⣭⣵⣦⡀   ⢀⣴⣄⡀
           ⢠⣾⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣦   ⠈⢻⣇
          ⢠⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣧   ⣼⡟
   ███╗   ██╗███████╗███████╗████████╗
   ████╗  ██║██╔════╝██╔════╝╚══██╔══╝
   ██╔██╗ ██║█████╗  █████╗     ██║
   ██║╚██╗██║██╔══╝  ██╔══╝     ██║
   ██║ ╚████║███████╗███████╗   ██║
   ╚═╝  ╚═══╝╚══════╝╚══════╝   ╚═╝
```

## Contents

* [Start Here](#start-here)
* [Find The Right Doc](#find-the-right-doc)
* [Common Questions](#common-questions)
* [Project Links](#project-links)

## Start Here

* [Install neet](https://github.com/ado11231/neet#install) from a release or the latest code.
* Run `neet`. Use arrows to move, `Enter` to open, `Esc` to go back, and `?` for help.
* For a full scan, give your terminal [Full Disk Access](https://github.com/ado11231/neet/blob/master/docs/INTERFACE.md#skipped).

## Find The Right Doc

| Doc | Purpose |
| --- | --- |
| [Features](https://github.com/ado11231/neet/blob/master/docs/FEATURES.md) | Current and planned features. |
| [Interface](https://github.com/ado11231/neet/blob/master/docs/INTERFACE.md) | Screens, keys, and actions. |
| [Safety](https://github.com/ado11231/neet/blob/master/docs/SAFETY.md) | File limits, checks, and backups. |
| [Roadmap](https://github.com/ado11231/neet/blob/master/docs/ROADMAP.md) | Finished work and next steps. |
| [Architecture](https://github.com/ado11231/neet/blob/master/docs/ARCHITECTURE.md) | Code layout, builds, and releases. |
| [Docs Guide](https://github.com/ado11231/neet/blob/master/docs/README.md) | Where updates go and how to write them. |
| [Changelog](https://github.com/ado11231/neet/blob/master/docs/CHANGELOG.md) | App release notes. |
| [Library Changelog](https://github.com/ado11231/neet/blob/master/docs/CHANGELOG-CORE.md) | Library release notes. |

## Common Questions

* **Can I undo cleanup?** Files usually go to Trash and Finder's Put Back restores them. Docker reset needs a manual restore. Docker prune, simulator removal, and emptying Trash are permanent. Each asks first. See [Safety](https://github.com/ado11231/neet/blob/master/docs/SAFETY.md).
* **Why does the scan say at least?** Some folders could not be read. Open [Skipped](https://github.com/ado11231/neet/blob/master/docs/INTERFACE.md#skipped) for the reasons.
* **Why does Finder show more free space?** It includes space macOS can clear. [Home](https://github.com/ado11231/neet/blob/master/docs/INTERFACE.md#home) explains both numbers.
* **Can chat cleanup remove cloud history?** No. It moves local transcripts only. See [AI Tools](https://github.com/ado11231/neet/blob/master/docs/INTERFACE.md#ai-tools).
* **Can I add cleanup rules?** Yes, within fixed path limits. See [Cleanup Rules](https://github.com/ado11231/neet/blob/master/docs/SAFETY.md#cleanup-rules).

## Project Links

* [Releases](https://github.com/ado11231/neet/releases): Mac downloads and installer.
* [crates.io](https://crates.io/crates/neet): the published Rust package.
* [Issues](https://github.com/ado11231/neet/issues): remaining work, bugs, and tests.
