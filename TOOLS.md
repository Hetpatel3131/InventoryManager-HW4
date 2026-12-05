# Developer Tool Exploration

For this project, I used the Inventory Manager from the Homework 1 instructor checkpoint. I explored two tools from different categories: Ruff for code quality and MkDocs for documentation. The `evidence/` folder contains the original source snapshot, command output, and before-and-after comparisons. Project assistance is documented in `AI_ASSISTANCE.md`.

## Tool 1: Ruff — Code Quality

### What problem does this tool solve?

Running Inventory Manager tells me whether a menu option works for the input I tried. Ruff checks the Python source for problems or simplifications I might miss while using the program. It can also format the file so that details such as quotation marks and line breaks are consistent.

### How did I use it?

The project uses Ruff 0.17.5, installed in a virtual environment from `requirements-dev.txt`. The settings in `pyproject.toml` include an 88-character line length, a Python 3.10 syntax target, and the `FURB122` rule for loops that repeatedly write to a file.

The baseline checks on the original source were:

```bash
python -m ruff check inventory_manager.py
python -m ruff format --check inventory_manager.py
```

### What did it find, change, or automate?

Ruff reported one `FURB122` finding in `save_inventory()`. The original function used a loop that called `file.write()` once for each inventory item. Ruff suggested passing the formatted records to `file.writelines()` instead. The separate formatting check also reported that `inventory_manager.py` needed formatting.

### What did I change in response?

The following commands applied the suggested fix and formatted the source file:

```bash
python -m ruff check --fix inventory_manager.py
python -m ruff format inventory_manager.py
```

The revised save function passes the records to `file.writelines()`. Each record still includes its ending newline, which matters because Inventory Manager expects one item per line when it reads the file again. The save/load comparison confirmed that the original and revised functions produced the same file contents for the cases checked.

### Before and After

| Check | Before | After |
| --- | --- | --- |
| Findings from the configured Ruff rules | 1 (`FURB122`) | 0 |
| Python source files needing formatting | 1 | 0 |
| Inventory summary using the sample data | 5 items, total quantity 52, 2 low-stock items | Same result |

The baseline results are in `evidence/before_ruff_lint.txt` and `evidence/before_ruff_format.txt`. The final results are in `evidence/after_ruff_lint.txt` and `evidence/after_ruff_format.txt`. The source changes are in `evidence/code_changes.diff`, and the behavior checks are in `evidence/behavior_verification.txt`.

For the final check in Codespaces, I ran `python -m ruff check .` and `python -m ruff format --check inventory_manager.py`. The Ruff screenshot for Blackboard shows both commands and their results: `All checks passed!` and `1 file already formatted`.

### Would I use this tool again?

I would use Ruff before committing changes to a Python project. It pointed me to a specific function and showed a change small enough to review. For a change to a save function, I would also check the saved file itself. In this project, preserving one inventory item per line mattered more than how the loop looked.

## Tool 2: MkDocs — Documentation

### What problem does this tool solve?

Someone opening Inventory Manager for the first time needs to know how to start it, what the menu options do, and how the inventory file is organized. MkDocs turns Markdown instructions into a website with navigation and search, so a user can go directly to the topic they need.

### How did I use it?

The project uses MkDocs 1.6.1, installed from the same `requirements-dev.txt` file as Ruff. The `mkdocs.yml` file sets the site name, selects the built-in theme, and defines the order of the five pages in the navigation menu. The page source files are in `docs/`.

I ran the following command in Codespaces to build the site. Strict mode makes the build fail if MkDocs reports a warning.

```bash
python -m mkdocs build --strict
```

### What did it find, change, or automate?

The Homework 1 checkpoint included a manual testing record, but it had no MkDocs configuration or documentation website. Once the Markdown pages and configuration were in place, MkDocs generated the HTML pages, navigation menu, and search index. The same build command can regenerate the site after a guide changes.

### What did I change in response?

The project now includes five pages:

| Page | What a reader can find there |
| --- | --- |
| Home | An overview of Inventory Manager and its documentation |
| Getting Started | How to start the program |
| User Guide | How to use the seven menu options |
| Data and Troubleshooting | The inventory file format, input rules, and common problems |
| Developer Tools | The commands used to check the code and build the documentation |

Git tracks the Markdown pages and `mkdocs.yml`. The generated `site/` folder is listed in `.gitignore` because MkDocs can rebuild it from those files.

### Before and After

| Check | Before | After |
| --- | --- | --- |
| MkDocs configuration | None | `mkdocs.yml` included |
| MkDocs source pages | 0 | 5 |
| Documentation website | None | HTML pages, navigation, and search generated |
| Strict build | No MkDocs build configured | Build completed successfully |

`evidence/before_docs.txt` records the starting condition. `evidence/after_mkdocs_build.txt` contains the recorded build output. The MkDocs screenshot for Blackboard shows my Codespaces command, `python -m mkdocs build --strict`, and the result, `Documentation built in 0.15 seconds`.

### Would I use this tool again?

I would use MkDocs again for a project like Inventory Manager. A new user looking for setup instructions and a developer looking for Ruff commands need different information. Giving each topic its own page makes both easier to find. For a script with only one or two instructions, I would use a README.

## Overall Reflection

MkDocs was the more useful tool for this project. The original checkpoint had a record of manual tests, but someone trying to use Inventory Manager still needed instructions. The new guide gives that person a place to look up a menu option or understand the inventory file. Ruff helped with a narrower task: simplifying the save function. What I learned from that change was to check the result that matters to the user. Ruff confirmed that the code passed its checks, and comparing the saved records confirmed that the file format stayed the same.

## Official Documentation Consulted

- [Ruff configuration](https://docs.astral.sh/ruff/configuration/)
- [Ruff formatter](https://docs.astral.sh/ruff/formatter/)
- [Ruff FURB122 rule for loops that write to a file](https://docs.astral.sh/ruff/rules/for-loop-writes/)
- [MkDocs getting started](https://www.mkdocs.org/getting-started/)
- [MkDocs configuration](https://www.mkdocs.org/user-guide/configuration/)