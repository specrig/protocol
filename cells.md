# cells/1

The model of a feature and an answer for each of its cells, as "Completing the
requirements" in `specrig/spec.md` asks for them, in a file `specrig-cells` reads.
It is part of the specification: one file per feature, in `tests/cells/`, committed
with the cases, written in spec mode and changed by every change to the feature. The
cases keep only the answers that are cases; the decisions, the facts and what is out
of scope live here, so the next change to the feature starts from them.

```
specrig-cells <service> [<cells.yaml>]
```

With no file it checks every `*.yaml` in `<service>/tests/cells/`, and a service with
none passes. `specrig-cells` is released with
[specrig-go](https://github.com/specrig/specrig-go) for each platform, as
`specrig-flows` is, so a project on any stack runs it without Go.

```yaml
specrig: cells/1
service: shop
feature: A customer pays for an order
touches:
  serves:
    - POST /orders/{id}/payments
  calls:
    - POST /payments
cells:
  - cell: serves POST /orders/{id}/payments × the same request again
    answer: case
    says: "payments.feature: Paying twice charges the customer once"
  - cell: calls POST /payments × the work done and the answer lost
    answer: question
    says: The provider charged the card and the answer timed out. Retry, or show the order as unpaid?
  - cell: an order cancelled × a payment for it
    answer: fact
    says: 'The payment form is shown only for an order awaiting payment: "Rule: Only an order awaiting payment can be paid", orders.feature'
```

| key | what |
|---|---|
| `feature` | what the model is of, in the requirements' words |
| `touches` | the operations and events of the feature, under the keys of `surface/1`: `serves`, `consumes`, `calls`, `publishes`. One the code does not have yet is new, and says so |
| `cells` | each cell of the model, in any order, the tool's and the agent's alike |
| `cell` | what is asked. A cell of an entry in `touches` is `<key> <entry> × <kind>`; any other is the agent's own, worded freely |
| `answer` | `case`, `as`, `fact`, `out` or `question`, as `specrig/spec.md` defines them |
| `says` | the answer itself: for `case`, `<file>: <title>`, the file by its path below `tests/` or any tail of it |

The kinds for each key:

| key | kinds |
|---|---|
| `serves`, `consumes` | zero or negative; empty or missing; enormous; malformed; unknown or someone else's; the same request again; two at the same time |
| `consumes` besides | delivered out of order; naming what does not exist; failing while it is handled |
| `calls` | no answer; a refusal; nonsense; the work done and the answer lost; stopping between the call and its record |
| `publishes` | the record saved and the publish failed; published and the record not saved |

## What the tool does

It reads `<service>/tests/surface.yaml` and the cases under `<service>/tests/`, then,
for each file:

1. adds to the file every cell of `touches` it lacks, with no answer, after the
   cells already there, and writes the file back;
2. names each entry of `touches` the surface does not have, as new;
3. names, as open, a cell with no answer or an unknown one, a `says` that is empty,
   and a `case` that names no case below `tests/` — a case renamed or deleted
   included;
4. lists the questions, which go to the owner, and the count of each answer.

It fails while a cell is open or a question is: a specification with either is not
finished. A file of a newer `cells/` version is refused.

## Fixtures

[fixtures/cells](fixtures/cells) holds one service, `service/`, and a directory per
case: `before.yaml` is the file given, `after.yaml` the file as the tool leaves it,
and `expect.yaml`, `specrig: cells-fixtures/1`, the entries named as new, the cells
named as open, the cells answered by a question, and whether it fails.
