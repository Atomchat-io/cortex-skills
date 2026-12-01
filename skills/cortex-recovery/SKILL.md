---
name: cortex-recovery
description: Configure inactivity recovery for a Cortex agent — the proactive messages it sends when the customer goes quiet, and when the conversation closes after them. Covers the default mode (one sequence for every conversation) and the custom mode (up to five recoveries, each with its own condition, attempts, schedule, close time and registry field). Use this whenever someone wants follow-ups, reminders, re-engagement, abandoned-conversation handling or a different follow-up per situation, and whenever a recovery fires when it should not, or never fires.
---

# Inactivity recovery

When the customer stops replying, a Cortex can send **up to three proactive messages**, then close
the conversation. All of it lives in one Cortex-level field, `inactivityRecovery`. It is the only
inactivity mechanism there is.

## Two modes

| | default mode | custom mode |
|---|---|---|
| who gets it | every conversation that goes quiet | only conversations matching a recovery's `condition` |
| shape | `recoveryAttempts`, `recoveryPrompts`, `closeTimeout`, `schedule` at the root | `mode: "custom"` + up to 5 `recoveries`, each with all of those + `condition` |
| no match | — | **no message is sent**; the conversation closes after `noMatchCloseTimeout` |

**Default mode is the right answer unless the follow-up genuinely differs by situation.** One
sequence for everyone is easier to reason about and costs nothing per wake. Reach for custom mode
when the person describes different cases — *"si pidió cotización insistile dos veces, si sólo
saludó no le escribas"* — or wants to mark the contact with which case applied.

Switching modes keeps the other mode's fields stored: the default sequence comes back if they switch
back. A missing `mode` **is** the default mode.

## The timers stack

Each delay is measured from the previous step, not from when the customer went quiet, and the
**close timeout starts after the last attempt** rather than bounding the whole thing:

```
recoveryAttempts: [{ value: 5, unit: "minutes" }]
closeTimeout:     { value: 30, unit: "minutes" }
```

reads as *"5 minutes of silence → send → 30 more minutes → close"*: **35 minutes** open, not 30.
With attempts of 5, 30 and 60 minutes and a 30-minute close it is just over two hours. Add them up
before telling anyone how long a conversation stays open.

Limits: at most **3 attempts**, each **≤ 12 hours**; `closeTimeout` ≤ 12 hours; units are `minutes`
or `hours` only. There are no days: a 24-hour WhatsApp service window means an attempt days later
could never be sent. Prompts can never outnumber attempts.

When the sequence ends the Cortex signals Flowbuilder, which routes the conversation through its
**inactivity-close exit** — a Flowbuilder branch, **not** one of your End nodes. Whatever should
happen to an abandoned conversation belongs to that branch. Any customer reply cancels the whole
chain at any point.

## Custom mode

### How a recovery is chosen

At the first attempt's time, **every active recovery's condition is judged in one call** against
the conversation transcript and its captured fields. The **first one in the list** whose condition
holds wins, and only that one runs. Paused ones (`active: false`) are not judged at all.

- **Nothing holds → nothing is sent.** That is the feature: not chasing someone who only said hola.
  The conversation still closes, after `noMatchCloseTimeout`.
- **The winner is kept for the later attempts.** Nothing in the conversation can change while the
  customer is silent, so it is judged again only if the recoveries' conditions or order were edited
  in the meantime.
- **If the judge fails, nothing is sent** (it fails closed). Custom mode means "only in these cases".
- The first wake is at the **shortest first attempt among active recoveries**, since the winner is
  not known yet; a winner whose first attempt is later is rescheduled to its own time.

### Writing conditions

Write conditions that **do not overlap**. List order is only the tie-break for when they do anyway,
so put the most specific first. `check_agent` warns when two recoveries share a condition.

Judge them like any routing condition: from what is visible in the transcript, about the customer's
situation, not about the agent's internals.

```
✅ El cliente pidió una cotización y todavía no confirmó la compra.
✅ El cliente agendó una visita pero no confirmó el horario.
❌ El agente está en el nodo de cotización.           ← not in the transcript
❌ El cliente está interesado.                          ← overlaps everything
```

A condition can reference a captured field with `/{keyword}` — the value is filled in before judging,
and a keyword that does not exist blocks publishing. Get real keywords from `list_catalog` with
`kind: "info_fields"`; never invent one.

### Schedule

`schedule: { enabled: true, days: { mon: { start: "09:00", end: "19:00" }, … } }` — `mon`…`sun`,
`HH:mm` in the **Cortex's timezone**. A day left out is off; `end` before `start` crosses midnight;
`"24:00"` is end of day. With `enabled: false`, or no schedule, it sends at any hour.

An attempt that falls outside the window is **deferred** to the next window, not lost — unless the
24-hour service window would be over by then, in which case it is dropped. The next attempt counts
from when the deferred one actually went out. `enabled: true` with no day set is a publish error.

The default mode has the same `schedule`, at the root.

### Registry field

`registryField` + `registryValue`: when the recovery's message goes out, `registryField` is set to
`registryValue` on the contact — so Flowbuilder, reports or a later campaign can tell which case the
customer fell into. Set **both or neither** (one alone does nothing). `registryField` is an info
field keyword from `list_catalog` (one that does not exist is a publish warning, and nothing gets
written). Give each recovery its own value; two recoveries writing the same
field is a warning, because the value then says less than it looks.

### Prompts

`prompts[i]` is an **instruction** for attempt `i`, not the message itself: the agent still writes
the message from the conversation, following it. Leave it out and the agent writes a plain
re-engagement. How to write a good one is in `cortex-prompts` (*Recovery messages*).

## Changing it

These are `update_agent` operations. Edit **one recovery at a time**. Never rewrite `inactivityRecovery` with `set_flow` just to touch a
recovery: that resends every other recovery's prompts from memory.

| operation | |
|---|---|
| `set_flow` with `inactivityRecovery` | the whole object: `enabled`, `mode`, `noMatchCloseTimeout` and the default-mode fields. **Replaces it** — read it with `get_agent` and send it back whole, including `recoveries` |
| `set_recovery` | one recovery. With an existing `id`, only the keys given change. Without one it is added — `name`, `condition`, `attempts` and `closeTimeout` required — and an id is minted — the result lists it in `addedRecoveryIds`. `position` moves it in the priority order (0 first) |
| `remove_recovery` | by `id` |

Turning on custom mode from nothing, in one batch:

```json
{
  "operations": [
    { "op": "set_flow", "set": { "inactivityRecovery": {
        "enabled": true, "mode": "custom",
        "closeTimeout": { "value": 1, "unit": "hours" },
        "noMatchCloseTimeout": { "value": 2, "unit": "hours" },
        "recoveries": [] } } },
    { "op": "set_recovery", "recovery": {
        "name": "Cotización pendiente",
        "condition": "El cliente pidió una cotización y todavía no confirmó la compra.",
        "attempts": [{ "value": 30, "unit": "minutes" }, { "value": 4, "unit": "hours" }],
        "prompts": ["Retomá la cotización: recordale el modelo y el precio.",
                    "Ofrecé ayuda con la financiación y aclarale que puede responder más tarde."],
        "closeTimeout": { "value": 12, "unit": "hours" },
        "schedule": { "enabled": true, "days": {
            "mon": { "start": "09:00", "end": "20:00" }, "tue": { "start": "09:00", "end": "20:00" },
            "wed": { "start": "09:00", "end": "20:00" }, "thu": { "start": "09:00", "end": "20:00" },
            "fri": { "start": "09:00", "end": "20:00" }, "sat": { "start": "10:00", "end": "14:00" } } },
        "registryField": "estado_recupero", "registryValue": "cotizacion_pendiente" } }
  ]
}
```

The root `closeTimeout` is required even in custom mode. It belongs to the default mode, except for
one case: without `noMatchCloseTimeout`, it is also when an unmatched conversation closes. Set
`noMatchCloseTimeout` explicitly, so that close time is a decision someone made.

## Testing it

The MCP server cannot fire a recovery yet: `simulate_turn` plays customer messages only, and no time
passes in a simulation. Test the parts you can — `check_agent` for the structure, and a
`simulate_turn` conversation per case to confirm the transcript would show what each condition
looks for — then have the person fire the attempts from the builder's simulator, which judges every
active recovery and shows each verdict. Ask them for the verdicts, not just which recovery won, and
for one conversation that should match **nothing**.
