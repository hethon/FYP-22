# An Amharic Input Method for Android Optimized for Typing Speed and Accuracy

Documentation for our final year project: the project proposal and the other
project documents, written in LaTeX. Each document lives in its own folder and
is versioned and released independently.

## Collaboration workflow

Notes for group members on how we collaborate. We use a fork-based workflow.

1. **Fork** this repository.

1. **Clone your fork** and add this repository as the `upstream` remote, so you
   can fetch updates from it:

   ```bash
   git clone https://github.com/<you>/FYP-22.git # replace <you> with your username
   cd fpy-22
   git remote add upstream https://github.com/hethon/FYP-22.git
   ```

1. **Run the setup script.**

   The script installs the CLI tools used by this repository, including
   `tectonic`, `biber`, `badness`, `knope`, `latexdiff`, and `prek`.

   It also installs Git hooks that automatically run formatting and linting
   checks before each commit, and a full build before each push.

   **Linux / macOS:**

   ```bash
   ./setup.sh
   ```

   **Windows (CMD / PowerShell):**

   ```cmd
   .\setup
   ```

   Restart your terminal afterwards.

1. **Create a branch** from an up-to-date `master`:

   ```bash
   git switch master
   git pull --rebase upstream master
   git switch -c my-change
   ```

1. **Make your changes and commit them.**

   Git hooks automatically run checks before each commit and a full build before
   each push. If any check reports an issue, fix it, stage the updated files,
   and try again.

   Use commit message scopes corresponding to the document your changes affect.
   For example:

   - `(proposal): describe your changes`
   - `(fypI): describe your changes`

   ```bash
   git add -A
   git commit -m "(proposal): describe your changes"
   ```

1. **If your change affects a document's content, document it with knope.**

   Skip this for changes that don't (CI, scripts, this README).

   From the repository root:

   ```bash
   knope document-change
   ```

   Pick the type that fits:

   - `patch`: typos, formatting fixes, minor corrections
   - `minor`: new sections, figures, substantial content updates
   - `major`: major restructuring or significant changes

   Commit the file knope generated in `.changeset/`.

1. **Push your branch** to your fork:

   ```bash
   git push -u origin my-change
   ```

1. **Open a pull request** against this repository's `master`.

   Opening a pull request triggers CI, which builds the documents in your branch
   and generates a **markup PDF** highlighting your changes. Reviewers use the
   markup PDF alongside the source code to review your changes.

   PRs are merged with **Rebase and merge**. If `master` moves while your PR is
   open, update your branch with:

   ```bash
   git fetch upstream
   git rebase upstream/master
   git push --force-with-lease
   ```

1. **After your pull request is merged**, synchronize your local `master` with
   the upstream repository, then delete your feature branch and update your
   fork:

   ```bash
   git switch master
   git pull --rebase upstream master
   git branch -d my-change
   git push origin master :my-change
   ```

   You're now ready to contribute again. To make another change, repeat the
   workflow starting from step 4.

## Editor Setup: VS Code

VS Code is the preferred editor for this repository. The configuration lives in
`.vscode/`, so it works out of the box. Other editors work, but you would have
to configure all of that yourself.

Install [VS Code](https://code.visualstudio.com/) if you haven't already, open
the repository folder, and install the extensions listed in
`.vscode/extensions.json` (search `@recommended` in the Extensions view).

What each extension does:

- **badness** (`jolars.badness`): formatter, linter and language server for
  LaTeX and BibTeX. It formats on save and shows warnings as you type, such as
  undefined citations. These are the same checks the git hooks run.
- **LaTeX Workshop** (`james-yu.latex-workshop`): builds the document and shows
  the PDF inside VS Code.
- **Code Spell Checker** (`streetsidesoftware.code-spell-checker`): underlines
  misspelled words in your source.

What this gives you:

- **Build on save:** the PDF is rebuilt every time you save, no manual build
  command.
- **Built-in PDF viewer** in a tab next to your source.
- **Forward search:** jump from the cursor in the source to the matching spot in
  the PDF (`Ctrl+Alt+J`).
- **Inverse search:** `Ctrl+click` a spot in the PDF to jump to the source line.
- **Format on save**
- **Linting**
- **Spell checking**
