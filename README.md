# Working directory

Root of a personal cross-OS agent environment. Three machines, one user,
controlled from any of them or from a phone.

## Layout

| Path | What it is | Repo |
| --- | --- | --- |
| `docs/decisions/` | the decisions that outlive a conversation | this repo |
| `dm/` | the session layer, forked | [kirre-bylund/dm](https://github.com/kirre-bylund/dm) |
| `bastion/` | the control plane | [kirre-bylund/bastion](https://github.com/kirre-bylund/bastion) |

`dm/` and `bastion/` are separate repositories cloned here. This root repo holds
only the decisions and the notes that span both.

## Read first

- [0001 — Session layer](docs/decisions/0001-session-layer.md): `dm` in WSL2,
  not ConPTY.
- [0002 — Adoption scope](docs/decisions/0002-adoption-scope.md): what `dm` and
  Copilot CLI already give us.
- [0003 — Hierarchy](docs/decisions/0003-hierarchy.md): one root, many dms,
  outbound-only.

## The shape

```
bastion  (always-on host, the only thing with an inbound port)
├── dm@laptop        (WSL2)
│   ├── pane  w1p1   Linux agent, unix socket
│   └── dm@container (sub-dm, own state dir)
├── dm@desktop       (WSL2)
└── dm@server        (Linux)
```

Ownership never moves up. A pane belongs to the dm that spawned it. `bastion`
is a view and a router, never a dependency.
