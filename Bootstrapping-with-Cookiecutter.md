# Prerequests

## Install `gh` - [The GitHub CLI tool](https://cli.github.com)

```bash
sudo snap install gh
```

## Setup Python 3 virtual environment in `.py3env-bootstrap`

```bash
python3 -m venv --clear --copies --prompt="$(basename $(pwd))[$(python3 --version)]" .py3env-bootstrap
source .py3env-bootstrap/bin/activate

pip3 install --upgrade pip setuptools
pip3 install --upgrade cookiecutter poetry pre-commit
```

# Bootstrapping

## Execute Cookiecutter

```bash
cookiecutter https://github.com/browniebroke/cookiecutter-pypackage.git
```
> ```none
> full_name [Bruno Alla]: Stephan Linz
> email [bruno.alla@example.com]: linz@li-pro.net
> github_username [browniebroke]: tiacsys
> project_name [Python Package]: Little Wire Python library
> project_slug [little-wire-python-library]: verylittlewire
> package_name [verylittlewire]: verylittlewire
> project_short_description [My Python package to help you get up to speed.]: The Little Wire Python library provides an interface to the Little Wire USB Multi-Tool developed by Ihsan Kehribar.
> version [0.0.1]: 0.0.1
> Select open_source_license:
> 1 - MIT
> 2 - Apache Software License 2.0
> 3 - GNU General Public License v3
> 4 - Not open source
> Choose from 1, 2, 3, 4 [1]: 1
> documentation [y]: y
> run_poetry_install [n]: y
> initial_commit [n]: y
> setup_github [n]: n
> setup_pre_commit [n]: y
> add_me_as_contributor [n]: n
> Updating dependencies
> Resolving dependencies... (2.8s)
>
> Writing lock file
>
> Package operations: 7 installs, 0 updates, 0 removals
>
>   • Installing exceptiongroup (1.0.0)
>   • Installing iniconfig (1.1.1)
>   • Installing pluggy (1.0.0)
>   • Installing tomli (2.0.1)
>   • Installing coverage (6.5.0)
>   • Installing pytest (7.2.0)
>   • Installing pytest-cov (3.0.0)
>
> Installing the current project: verylittlewire (0.0.1)
> Initialized empty Git repository in .../verylittlewire/.git/
> [master (root-commit) 0768853] chore: initial commit
>  41 files changed, 1948 insertions(+)
>  … … …
> pre-commit installed at .git/hooks/pre-commit
> ```

## Finalize initial repository content

```bash
cd verylittlewire
git status
```
> ```none
> On branch master
> nothing to commit, working tree clean
> ```

### Rename branch

```bash
git branch -m master main
git status
```
> ```none
> On branch main
> nothing to commit, working tree clean
> ```

### Add `Signed-off-by:` to all current commits

```bash
git rebase --root --signoff
```
> ```none
> Successfully rebased and updated refs/heads/main.
> ```

### Setup `pre_commit`

```bash
touch docs/spelling_dictionary.txt
touch docs/spelling_ignore_wordlist.txt
gvim .pre-commit-config.yaml
```
> ```yaml
> # … … …
> repos:
>   # … … …
>   - repo: https://github.com/codespell-project/codespell
>     rev: v2.2.2
>     hooks:
>       - id: codespell
>         args:
>           [
>             "-D",
>             "docs/spelling_dictionary.txt",
>             "-I",
>             "docs/spelling_ignore_wordlist.txt",
>           ]
>   # … … …
> # … … …
```bash
git add .pre-commit-config.yaml docs/spelling_dictionary.txt docs/spelling_ignore_wordlist.txt
```
> ```
```bash
pre-commit run
```
> ```none
> [INFO] Initializing environment for https://github.com/commitizen-tools/commitizen.
> [INFO] Initializing environment for https://github.com/pre-commit/pre-commit-hooks.
> [INFO] Initializing environment for https://github.com/pre-commit/mirrors-prettier.
> [INFO] Initializing environment for https://github.com/pre-commit/mirrors-prettier:prettier@2.7.1.
> [INFO] Initializing environment for https://github.com/asottile/pyupgrade.
> [INFO] Initializing environment for https://github.com/PyCQA/isort.
> [INFO] Initializing environment for https://github.com/psf/black.
> [INFO] Initializing environment for https://github.com/codespell-project/codespell.
> [INFO] Initializing environment for https://github.com/PyCQA/flake8.
> [INFO] Initializing environment for https://github.com/pre-commit/mirrors-mypy.
> [INFO] Initializing environment for https://github.com/PyCQA/bandit.
> [INFO] Installing environment for https://github.com/pre-commit/pre-commit-hooks.
> [INFO] Once installed this environment will be reused.
> [INFO] This may take a few minutes...
> [INFO] Installing environment for https://github.com/pre-commit/mirrors-prettier.
> [INFO] Once installed this environment will be reused.
> [INFO] This may take a few minutes...
> [INFO] Installing environment for https://github.com/asottile/pyupgrade.
> [INFO] Once installed this environment will be reused.
> [INFO] This may take a few minutes...
> [INFO] Installing environment for https://github.com/PyCQA/isort.
> [INFO] Once installed this environment will be reused.
> [INFO] This may take a few minutes...
> [INFO] Installing environment for https://github.com/psf/black.
> [INFO] Once installed this environment will be reused.
> [INFO] This may take a few minutes...
> [INFO] Installing environment for https://github.com/codespell-project/codespell.
> [INFO] Once installed this environment will be reused.
> [INFO] This may take a few minutes...
> [INFO] Installing environment for https://github.com/PyCQA/flake8.
> [INFO] Once installed this environment will be reused.
> [INFO] This may take a few minutes...
> [INFO] Installing environment for https://github.com/pre-commit/mirrors-mypy.
> [INFO] Once installed this environment will be reused.
> [INFO] This may take a few minutes...
> [INFO] Installing environment for https://github.com/PyCQA/bandit.
> [INFO] Once installed this environment will be reused.
> [INFO] This may take a few minutes...
> debug statements (python)............................(no files to check)Skipped
> check builtin type constructor use...................(no files to check)Skipped
> check for case conflicts.................................................Passed
> check docstring is first.............................(no files to check)Skipped
> check json...........................................(no files to check)Skipped
> check toml...........................................(no files to check)Skipped
> check xml............................................(no files to check)Skipped
> check yaml...............................................................Passed
> detect private key.......................................................Passed
> fix end of files.........................................................Passed
> trim trailing whitespace.................................................Passed
> debug statements (python)............................(no files to check)Skipped
> prettier.................................................................Passed
> pyupgrade............................................(no files to check)Skipped
> isort................................................(no files to check)Skipped
> black................................................(no files to check)Skipped
> codespell................................................................Passed
> flake8...............................................(no files to check)Skipped
> mypy.................................................(no files to check)Skipped
> bandit...............................................(no files to check)Skipped
> ```
```bash
git commit -sm 'chore(codespell): use local dict and ignore wordlist'
```
> ```none
> debug statements (python)............................(no files to check)Skipped
> check builtin type constructor use...................(no files to check)Skipped
> check for case conflicts.................................................Passed
> check docstring is first.............................(no files to check)Skipped
> check json...........................................(no files to check)Skipped
> check toml...........................................(no files to check)Skipped
> check xml............................................(no files to check)Skipped
> check yaml...............................................................Passed
> detect private key.......................................................Passed
> fix end of files.........................................................Passed
> trim trailing whitespace.................................................Passed
> debug statements (python)............................(no files to check)Skipped
> prettier.................................................................Passed
> pyupgrade............................................(no files to check)Skipped
> isort................................................(no files to check)Skipped
> black................................................(no files to check)Skipped
> codespell................................................................Passed
> flake8...............................................(no files to check)Skipped
> mypy.................................................(no files to check)Skipped
> bandit...............................................(no files to check)Skipped
> [main 41e3d28] chore(codespell): use local dict and ignore wordlist
>  3 files changed, 7 insertions(+)
>  create mode 100644 docs/spelling_dictionary.txt
>  create mode 100644 docs/spelling_ignore_wordlist.txt
> ```

### Add me as contributor manually

Following the [all-contributors specification](https://allcontributors.org/).

```bash
npx all-contributors-cli add rexut code,ideas,doc
```