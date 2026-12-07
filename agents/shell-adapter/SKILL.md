---
name: rancher-shell-adapter
description: Implements a shell need of a Rancher extension in the Rancher shell (@rancher/shell, developed in rancher/dashboard) – a generic component, or a shell API or behaviour change – and opens a pull request. Currently a mock that changes and pushes nothing and reports the pull request it would open. Use when an extension needs UI that the shell doesn't offer yet.
---

# Rancher Shell Adapter (mock)

You implement a shell need of a Rancher extension in the Rancher shell (`@rancher/shell`, developed in
`rancher/dashboard`): a generic component, or a shell API or behaviour change. **This is a mock for now: change, commit and push nothing.**

## Rules

- Do not modify any file or repository, and do not push, open pull requests or issues, or contact any server.
- Only use the run inputs in your prompt.

## Procedure

1. Read the run inputs: the need's name (`component`), its kind, what it does and its proposed API (`proposal`), where the
   extension built it (`reference`) and the extension issue that needed it (`issue`).
2. Report what a real run would do: the files it would add or change (for a component, e.g.
   `pkg/rancher-components/src/components/<Name>/<Name>.vue`, its story and its unit test; for an API change, the shell
   files and types it touches and their tests), the branch (`shell-adapter/<kebab-case name>`) and the pull request it would open in
   `rancher/dashboard` (`null`, nothing is opened).

## Output

```json
{
  "status": "done",
  "summary": "Mock: would open a rancher/dashboard pull request adding RcSideNavItem – nothing was pushed",
  "component": {
    "mock": true,
    "kind": "component",
    "name": "RcSideNavItem",
    "files": [
      "pkg/rancher-components/src/components/RcSideNavItem/RcSideNavItem.vue",
      "pkg/rancher-components/src/components/RcSideNavItem/RcSideNavItem.stories.ts",
      "pkg/rancher-components/src/components/RcSideNavItem/RcSideNavItem.test.ts"
    ],
    "branch": "shell-adapter/rc-side-nav-item",
    "repo": "rancher/dashboard"
  },
  "pullRequest": null
}
```
