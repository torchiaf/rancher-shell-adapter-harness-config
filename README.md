# rancher-shell-adapter-harness-config

An AI pipeline that adapts the Rancher shell ([`rancher/dashboard`](https://github.com/rancher/dashboard)) to the needs
of Rancher extensions such as [`rancher-ai-ui`](https://github.com/rancher/rancher-ai-ui): it implements a shell need –
a generic component or a shell API change – and opens a pull request. **Currently a mock**: its only agent reports the pull request it
would open and changes and pushes nothing.

It is a configuration for [Rancher Harness](https://github.com/torchiaf/rancher-harness), which runs it. It is called
by another harness: the Shell Proposer of
[rancher-ai-ui-harness-config](https://github.com/torchiaf/rancher-ai-ui-harness-config) starts one run per shell
need it finds, through this harness's MCP endpoint.

## Pipeline

| Step | Agent | What it does |
|---|---|---|
| `adapt` | Shell Adapter | A mock: reports the files, branch and `rancher/dashboard` pull request it would create for the need. |

A run's inputs (`inputs` in `harness.config.json`) are the **component** name (`component`, required, e.g.
`RcSideNavItem`), the **proposal** (`proposal`: what it does and its API), the **reference implementation**
(`reference`: where the extension built it) and the extension's **GitHub issue** (`issue`).

```text
harness.config.json                   steps, limits, runners, run inputs, target repo
agents/shell-adapter/                 the agent (SKILL.md + agent.json)
mcp/mcp.json                          MCP servers (none yet)
```

## Run it

Locally, next to the Rancher AI UI harness (port 4848), with its own port, settings and runs:

```bash
cd rancher-harness
RANCHER_HARNESS_CONFIG=../rancher-shell-adapter-harness-config/harness.config.json \
RANCHER_HARNESS_SETTINGS=$PWD/harness.settings.shell-adapter.json \
RANCHER_HARNESS_RUNS=$PWD/.runs-shell-adapter \
  node src/cli.ts dashboard --port 4850
```

Its MCP endpoint is then `http://localhost:4850/mcp`, the default `SHELL_ADAPTER_HARNESS_URL` of the Rancher AI UI
harness.

In a cluster, install the harness chart with this repository as its configuration, next to the Rancher AI UI harness:

```bash
node src/cli.ts bundle ../rancher-shell-adapter-harness-config --out ~/shell-adapter.values.json
helm upgrade --install rancher-harness-shell-adapter ./chart/rancher-harness -n rancher-harness \
  -f ~/shell-adapter.values.json --set deployRancher.enabled=false
```

The release name contains `rancher-harness`, so its Service is `rancher-harness-shell-adapter`. `deployRancher` is off:
the test Rancher's namespace belongs to the Rancher AI UI harness release.

and set `SHELL_ADAPTER_HARNESS_URL=http://rancher-harness-shell-adapter.rancher-harness.svc.cluster.local` in the
Rancher AI UI harness (`--set settings.env.SHELL_ADAPTER_HARNESS_URL=…`).
