# Getting started

This guide covers the usual workflow for this environmental data science class: open the project, start JupyterLab, save coursework, and publish changes to GitHub.

## The important terms

- **Notebook**: an `.ipynb` file containing code cells, written notes, and outputs.
- **JupyterLab**: the app you use in a browser to open notebooks and project files.
- **Jupyter server**: the running program that connects the browser to the files and Python kernel on your computer.
- **Kernel**: the Python process that runs notebook cells.

For this project, use **JupyterLab** for class notebooks. The browser is just its interface; your files are saved on your computer.

## Open the correct project folder

The project folder is:

```text
/Users/basith/coding/environmental data science/environmental-data-science
```

In VS Code, choose **File → Open Folder...** and open that `environmental-data-science` folder. This is the inner folder that contains this guide, `.gitignore`, `README.md`, `.venv`, and your notebook. Do not open or run Git commands from the outer `environmental data science` folder.

The outer workspace and this inner project folder both have Git metadata and point to the same GitHub remote. Use the inner `environmental-data-science` folder consistently to avoid editing or syncing the wrong copy. The GitHub repository is [Basith-S/environmental-data-science](https://github.com/Basith-S/environmental-data-science).

## Start JupyterLab each time

Open a terminal in VS Code (**Terminal → New Terminal**) and run:

```bash
cd "/Users/basith/coding/environmental data science/environmental-data-science"
source .venv/bin/activate
jupyter lab
```

JupyterLab should open in your browser, usually at a `localhost` address. Keep this terminal running while you use JupyterLab: it is hosting the server. If you stop the server or close that terminal, the browser may show a server connection error. Start it again by rerunning the commands above.

When finished, save your notebook, then press **Ctrl+C** in the terminal running JupyterLab and confirm shutdown if asked. This stops the server, not your saved files. You do not need to keep a terminal open when you are not running JupyterLab.

If JupyterLab is open but shows a connection error, the server is probably stopped. Restart it using the commands above and refresh the browser tab.

## Work on notebooks and files

In JupyterLab's file browser, open a notebook or create one with **File → New → Notebook**, then choose the Python kernel from this project's `.venv`. Use **Shift+Enter** to run a cell. Save notebooks with descriptive names, for example:

```text
week-01-introduction.ipynb
```

Keep coursework in this repository. A useful layout as the class grows is:

```text
environmental-data-science/
├── notebooks/       # Class notebooks (.ipynb)
├── src/             # Reusable Python code
├── data/
│   ├── raw/         # Original data, when class rules allow it
│   └── processed/   # Derived data, when appropriate
├── README.md
└── GETTING_STARTED.md
```

Create folders in JupyterLab's file browser when you need them, and follow any folder or naming rules from your instructor. The `.venv` folder is the local Python environment; `.gitignore` excludes it and Jupyter's checkpoint files from Git.

This repository is **public**. Anyone can see files you push to GitHub. Do not commit passwords, tokens, private or restricted class data, or large datasets. Check the course rules before sharing data; `.gitignore` does not automatically exclude every data file.

## Save changes to GitHub

Saving a notebook saves it on your computer. It does **not** upload it to GitHub automatically. From a terminal opened in the inner project folder, check what changed:

```bash
git status
```

Then add the specific file(s), commit them, and push:

```bash
git add week-01-introduction.ipynb
git commit -m "Add week 1 notebook"
git push
```

If you put the notebook in `notebooks/`, use `git add notebooks/week-01-introduction.ipynb` instead. Substitute your actual file name. Avoid `git add .` until you are comfortable checking exactly what it would include.

Before starting work, if you changed files on GitHub's website or another computer, first make sure `git status` shows no uncommitted changes, then get those updates:

```bash
git pull --ff-only
```

Do not run `git pull` over local uncommitted work. If Git reports a conflict or asks for credentials, stop and resolve that before continuing; never put passwords or access tokens into a notebook or source file.

## If you prefer notebooks inside VS Code

VS Code can also open and run `.ipynb` files directly. That is an alternative interface, not a different notebook format. In VS Code, open the inner project folder, open the notebook, and select the `.venv` Python kernel. You do not need a JupyterLab server running for VS Code's integrated notebook workflow. Choose either interface for a work session rather than trying to keep both running.
