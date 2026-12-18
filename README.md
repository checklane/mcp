<p>
  <a href="https://checklane.sh/docs/organization/mcp">
    <img src="https://raw.githubusercontent.com/checklane/.github/main/profile/banner.png" alt="Checklane MCP server" width="100%">
  </a>
</p>

# Checklane MCP server

Checklane’s remote MCP server at `https://mcp.checklane.sh` connects your coding agent to your GitHub Actions runs, failed step logs, cache and spend. Once it finds what broke, the agent can re-run failed jobs, cancel a run or open a pull request to move jobs to a smaller runner.

## Connect your agent

The server runs over Streamable HTTP at `https://mcp.checklane.sh` and uses OAuth 2.1 with dynamic client registration. Sign in through your browser for the Checklane organization you’re in.

### Claude Code

```sh
claude mcp add --transport http checklane https://mcp.checklane.sh
```

Run `/mcp` and pick `checklane` to sign in.

### Claude

Open Settings, Connectors and add a custom connector with `https://mcp.checklane.sh`.

### Cursor

Add Checklane to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "checklane": {
      "url": "https://mcp.checklane.sh"
    }
  }
}
```

### VS Code

```sh
code --add-mcp '{"name":"checklane","type":"http","url":"https://mcp.checklane.sh"}'
```

### Codex

```sh
codex mcp add checklane --url https://mcp.checklane.sh
codex mcp login checklane
```

For any other MCP client, add `https://mcp.checklane.sh` as a remote HTTP MCP server.

## Tools

The server exposes 24 tools (16 read-only, 6 actions and 2 for feedback). Every call runs under your OAuth session and respects your Checklane organization role.

### What it can read

- `get_overview`, `list_workflows`, `get_workflow`: CI pass rates, duration and workflow history over a time range.
- `list_runs`, `get_run`, `list_jobs`, `get_job`: workflow runs, jobs and per-step CPU, memory, disk and network stats.
- `get_job_log`: a job’s log with the lines from the step that failed.
- `get_runners_summary`: queued and running jobs alongside active vCPUs.
- `list_size_suggestions`: jobs that would cost less on a smaller machine and the `runs-on` label to change.
- `get_cache_usage`, `list_cache_entries`, `list_cached_disks`: repository cache usage, keys and persistent disks.
- `get_billing`, `get_organization`, `list_members`: credit balance, spend this billing period, organization settings and members.

### What it can change

- `rerun_failed_jobs`: re-run a finished run’s failed and cancelled jobs on GitHub.
- `cancel_run`: cancel a queued or running workflow run on GitHub.
- `open_size_pull_requests`: open pull requests that move jobs to a smaller runner size after showing you each file’s diff. Nothing merges until you merge it on GitHub.
- `delete_cache_entry`, `purge_cache`, `clear_cached_disks`: delete cache entries, purge a repository’s cache or clear cached disks (organization admins only).

`report_bug` and `send_feedback` send bug reports or product feedback to Checklane.

## Auth and permissions

Clients authenticate with OAuth 2.1 (Authorization Code with PKCE S256). They can request least-privilege scopes (`runs:read`, `runs:write`, `caches:read`, `caches:write`, `billing:read`, `organization:read`, `feedback:write`) or `checklane` for everything your role allows. You need a Checklane account in an organization that installed the Checklane GitHub App. Disconnect an app any time under Settings, MCP.

---

[checklane.sh](https://checklane.sh) · [Docs](https://checklane.sh/docs) · [MCP setup](https://checklane.sh/docs/organization/mcp) · [llms.txt](https://checklane.sh/llms.txt) · [support@checklane.sh](mailto:support@checklane.sh)
