# Authenticated project files

The MCP client handles OAuth; ART MCP derives ownership from the authenticated
user. Choose a project slug and pass file paths relative to that project.
The server resolves the workspace path. No email, user ID, or mount path is a
tool argument.

| Tool | Arguments |
|---|---|
| `get_user_projects` | None |
| `upload_script`, `upload_data_file` | `project_slug`, `filename`, `content` |
| `list_shared_files` | Optional `project_slug`, `directory` (defaults to `.`) |
| `execute_code` | `project_slug`, `script_path` |
| `get_file_download_url` | `project_slug`, `filepath` |

An upload's `filename` is the complete project-relative destination. For
example, upload an input to `data/input.csv` and a script to `analysis/run.py`.
Execute `analysis/run.py` with the same project slug. The script starts in the
project root, so it reads `data/input.csv`, not `../data/input.csv`. Request a
download link using the same project slug and the relative output path.

Root-level paths such as `run.py` work too. Directories such as `scripts`,
`data`, `logs`, and `outputs` are optional; templates retain their own layout.

File-tool requests are scoped to the caller. The current Core subprocess can
still access its shared mount, so use trusted scripts until worker isolation is
available. A signed download link is a bearer credential: keep it private.
