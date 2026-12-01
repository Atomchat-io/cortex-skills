---
name: cortex-graph-schema
description: The structural contract of a Cortex agent graph — node types, edges and edge ordering, labels that become tool names, writing routing conditions, and reading a check_agent result. Use this whenever creating a Cortex, changing its structure, adding or removing nodes or transitions, or diagnosing a Cortex that routes to the wrong place.
---

# The Cortex graph

> **Cortex tools required.** This skill assumes the Cortex MCP server is connected. If tools like
> `list_agents` and `describe_agent_schema` are not available to you, stop and tell the user how to
> connect it — run the `cortex-setup` skill, which walks through getting a URL and key and writing
> the config for their agent. Advising on an agent you cannot read is worse than saying you are not
> connected.

**Field names come from `describe_agent_schema`, not from this document.** That tool derives its
answer from the schemas the write path validates against, so it cannot go stale. It returns the node
and edge contracts, the flow-level structures under `flowFields` (stages, typifications, tags, save
fields, timeout, inactivity recovery), and a minimal valid Cortex to start from. Call it before your
first write.

Whatever you write, **every id and keyword in it must come from `list_catalog`.** Invented values
are accepted and then silently inert — see `cortex-agent-building`.

This skill covers what a schema cannot express: the rules, and why they exist.

## Node types

Three:

| type | role |
|---|---|
| `start` | Where every conversation enters. Exactly one. Carries no logic. |
| `agent` | A step. Holds the Conversation Goal, tools, files, formats, required fields. |
| `end` | A terminal outcome. Its label is the Exit Port reported to Flowbuilder. |

Older Cortex documents may contain `selectAgent` or `tool` nodes. Those types have been removed —
they never had any runtime behaviour. If you read a Cortex that still has one, leave it in place and
tell the human; do not create new ones.

## Structural rules

`check_agent` reports these. Errors block a write; warnings do not.

**Entry** — error
- Exactly one `start`, with exactly one outgoing edge, targeting an **agent** node.
- Pointing Start at an End node yields a Cortex that cannot run, with no runtime error.
- A second edge out of Start is silently ignored — only the first is read.

**Targets** — error
- Every edge targets an `agent` or `end`. Anything else is inert: no tool, no error, no log.
- At least one `end` must exist.

**Labels** — warning, but treat as required
- Labels compile into the **tool names** the model picks between: `transfer_to_<label>`,
  `exit_<endLabel>`, `back_to_<label>`. "Ventas" and "ventas" become two near-identical tools
  separable only by description.
- Empty labels fall back to the literals `"default"` and `"other"`.
- Name the **destination**, distinctly.

**Conditions** — warning
- Every agent→agent edge needs a `conditionExpression`. Without one the model has only the target's
  name to route on.
- Edges into End nodes may omit it; the End node's description is used instead.

**Redundant edges** — warning
- No authored edge between nodes sharing a parent. They already reach each other, and the implicit
  path skips required field collection — so the authored duplicate creates an ungated route.

## Edge order is load-bearing

**A node's parent is the source of the first edge in the array that reaches it.** Reordering `edges`
can therefore reparent the tree — changing every implicit back- and sibling-transition — without any
node changing at all.

This is the main reason `update_agent` takes **operations** rather than arrays.

## The operations

One batch, applied in order, all or nothing. Anything you do not name is left exactly as it was.

| operation | |
|---|---|
| `update_node` | `nodeId` + the fields to merge. Collections are not settable here. |
| `set_node_item` | upsert one entry of `tools`, `httpTools`, `codeTools`, `mcpTools`, `infoCollection` or `knowledgeBases`, by its `id` |
| `remove_node_item` | drop one entry by `id` |
| `add_agent_node` | `parentId` + label, goal and condition. **Writes the transition for you.** |
| `add_end_node` | same, for an Exit Port |
| `add_transition` | a cross-tree or back edge between nodes that already exist |
| `update_transition` | merge into an edge's `data` |
| `reparent_node` | move a node under a different parent |
| `delete_node` · `delete_transition` | by id |
| `set_flow` | Cortex-level fields — System Instructions, save fields, stages, tags, `inactivityRecovery`. Only the keys given are touched, but each one is replaced whole |
| `set_recovery` · `remove_recovery` | one custom recovery of `inactivityRecovery`, by `id` — see `cortex-recovery` |

```json
{
  "operations": [
    { "op": "add_agent_node", "nodeId": "cierre", "parentId": "calificar",
      "label": "Cierre", "conversationGoal": "Cerrar la venta.",
      "condition": "El cliente confirmó que quiere avanzar." },
    { "op": "update_transition", "edgeId": "recepcion-info",
      "data": { "conditionExpression": "El cliente pregunta por precios u horarios." } },
    { "op": "delete_transition", "edgeId": "info-agendar" }
  ]
}
```

Two things follow from edge order being parenthood. **`add_agent_node` writes the parent transition
itself** — you never position it, so parenthood is right by construction. And every operation
appends or edits in place; nothing reorders, so no edit can silently reparent the tree.

You choose the `nodeId` for a node you create, which is what lets a later operation in the same
batch reference it.

Nodes can still be written as a full array through `nodes`, and their order carries no meaning —
but that path re-sends every prompt and every code tool body to change one field. Use it only to
rewrite a Cortex wholesale.

## Writing routing conditions

An edge condition is read by a model looking at the conversation. Write it as an **observable fact
about what has happened**, not an instruction:

| | |
|---|---|
| ✅ | `El cliente confirmó que quiere agendar una cita.` |
| ✅ | `El cliente preguntó por algo fuera de ventas: facturación, reclamos o soporte técnico.` |
| ❌ | `Ir al agente de agendamiento.` — an action, not a condition |
| ❌ | `Si es necesario.` — no observable content |
| ❌ | `El cliente está interesado.` — true of almost every conversation |

**Sibling conditions compete.** If two can be true at once the model picks arbitrarily and the Cortex
feels random. Make them mutually exclusive in fact, not just in intent. `check_agent` flags
semantically overlapping conditions — take those seriously; they are the most common cause of
unpredictable routing.

Descriptions are truncated at 500 characters.

## Building a tree

Start → one root agent → children. Draw parent→child edges and edges into End nodes, nothing else.
Back-to-parent and sibling transitions already exist. See `cortex-agent-building` for why.

A typical shape:

```
start
  └── Recepcion
        ├── Info      ──→ end: resuelto
        └── Agendar   ──→ end: cita_agendada
        └────────────────→ end: urgencia
```

`Info` and `Agendar` reach each other implicitly. Drawing that edge would be a warning and a bug.

## Positions

`position` is required by the schema but **ignored** — send `{ "x": 0, "y": 0 }`.

The builder owns canvas layout. It re-runs its own layout every time a Cortex is opened, anchored on
each parent and aware of real node sizes, and it freezes any group holding a node someone dragged.
Coordinates written from here would fight that, so the server discards them: an existing node keeps
exactly where it sits, and a new one is seeded below its parent for the builder to place properly.

Do not try to arrange the canvas. You cannot, and attempting it produces a worse layout than doing
nothing.

## Fields to leave alone

Preserve on read-modify-write; do not set:

| field | why |
|---|---|
| `isSuccess` | Canvas edge colour only |
| `overrideEndCondition` | Written by the UI, read by nothing |
| `composioScopeId` | Server-managed |
| `guardrails`, `adContext`, `timezone`, `voiceId` | Configured in the Atom UI |

## Reading `check_agent`

Returned automatically by `create_agent` and `update_agent`, and callable directly.

| section | meaning |
|---|---|
| `errors` | Structural problems. Fix before going further. |
| `warnings` | Authoring problems. Not blocking, usually real. |
| `flowbuilderImpact` | Which Flowbuilder flows embed this Cortex — who to warn about End node changes |
| `conditionConflicts` | Transition conditions too similar to each other |
| `whatsappFlowConflicts` | WhatsApp Flow prompts too similar to each other |

A non-empty `flowbuilderImpact` is not a problem to fix; it is a list of people to tell.

## When something looks wrong

- **"It never leaves the first node."** Required fields on that node. Look for `GateBlocked`.
- **"It jumps somewhere unexpected."** Overlapping conditions, or an authored sibling edge.
- **"It ended with `out_of_context`."** Loop protection after 5 consecutive transfers in one turn —
  usually two conditions that let it bounce between nodes.
- **"My edit did nothing."** The edge may target an ignored node type, or Start may have a second
  outgoing edge that is never read.
- **"The write was rejected for a node with no exit."** Correct — give it an edge to another agent or
  an End node. If you do not know which outcome the End should represent, ask rather than invent one:
  each exit is a Flowbuilder branch someone has to wire. See `cortex-agent-building`.
- **"The tree reshaped itself."** Edge order changed. Use operations.
