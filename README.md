# k8s-rbac-who-can

> Not "what can this account do" — "who in this cluster can do this".

**Status:** 🚧 In development

## Overview

Answer the reverse RBAC question: given a verb and resource, list every subject in the cluster that can perform it, including through aggregated roles.

## Features

- Reverse lookup from a verb plus resource (and optional namespace) to every matching subject
- Expands ClusterRoles, Roles and aggregation label selectors before matching
- Resolves ServiceAccounts, Users and Groups through both RoleBindings and ClusterRoleBindings
- Handles wildcards, `resourceNames` and subresources such as `pods/exec` correctly
- Marks escalation paths — `bind`, `escalate`, `impersonate` and secret reads that grant more
- JSON and CSV output suitable for attaching to an access review

## Stack

Go + cobra, `k8s.io/client-go`, `k8s.io/cli-runtime`, and the upstream RBAC evaluation helpers from `k8s.io/kubernetes/pkg/registry/rbac/validation`.

## Usage

```bash
k8s-rbac-who-can get secrets --namespace prod --show-escalation --output json
```

## License

MIT

---

Archived on 2026-11-05. The idea moved to [kubectl-can](https://github.com/moveeeax/kubectl-can/issues/2).
